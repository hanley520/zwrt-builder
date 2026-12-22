# zwrt-builder（独立构建仓库）

远端：<https://github.com/hanley520/zwrt-builder>（`main`）。ZWRT（SG350H / G7615AV5）**独立构建仓库**。本仓库放全部定制件，不放 OpenWrt 源码：

```
.github/workflows/build.yml   # workflow_dispatch 手动构建，源码按 SHA 钉死
configs/sg350h.config         # 含 12-15 LXC 补包（kmod-veth + 5 个 LXC applet）
configs/g7615av5.config       # 同上
feeds.conf.default            # 4 条锁定 SHA 的 feed，沿用当前 fork
patches/argon-theme.patch     # Argon 三文件补丁，构建时 git apply 到源码
SOURCE                        # 源码 SHA，默认 15f21c4a1342346522f4a75b22f34eea509386d6
README.md
```

设计依据见 `.archive/ZWRT-独立构建仓库评估-20261215.md`（决策定稿，已归档）。RTL 同构参考 `../rtl9617c-builder/`。

> **12-15 分离定案**：Argon 定制从 fork 移到本仓库 `patches/argon-theme.patch`（就是三文件净差异，`git apply` 实测可干净打在 `0aa12c8b8c` 上）；`hanley520/ZWRT` next 已回退为纯上游镜像 `0aa12c8b8c`，不带任何自有 commit。`SOURCE` 指向纯上游 SHA。构建时 workflow 自动 apply 补丁并做三处 grep 校验。
> **12-15 首次构建通过**：`hanley520/zwrt-builder` 已建仓并推送，dispatch `v0.11`（run `49549936616`，prerelease）两机型与 release job 全部成功；产物已发布在 Release v0.11（两机型 sysupgrade/initramfs/manifest/buildinfo + `SOURCE.txt` + `sha256sums`）。

## 为什么拆出来

- 上游 `fxfall/ZWRT` next 更新快（12-14 33 条、12-15 25 条）；旧流程每次出包都要 fetch → merge → push → dispatch，push 还会触发 fork 的 `zwrt-ci-gate.yml` 失败。
- 新流程**只有改 `SOURCE` 才换源码**，构建与上游解耦；ccache restore 按「机型 + 源码 SHA」命中，不随 builder 提交漂移；key 末尾带 `run_id`，保证每次构建都能把新对象作为增量写回。
- 全部定制（configs / feeds / Argon 补丁 / workflow）都在 builder 仓；fork `hanley520/ZWRT` 仅作纯上游镜像，不再需要 merge 上游或维护自有 commit。
- Release 发在 builder 仓，用 `github.token`，不需要跨仓 PAT。

## 建仓与推送（12-15 已完成）

1. `hanley520/zwrt-builder` 已创建（Public、非 fork、默认分支 `main`）。
2. 本目录全部文件（含 `.github/` 隐藏目录）已推到 `main`；仓库加了 `.gitattributes`（`* text=auto eol=lf`），所有文件按 LF 存储。
3. 若继续给固件包签名：在 builder 仓 Settings → Secrets 里加 `ZWRT_APK_PRIVATE_KEY`，内容与旧仓相同（没有就留空，workflow 会自动跳过）。
4. fork `hanley520/ZWRT` 保持纯上游镜像：升级时只做 fast-forward（见下），不往里加任何定制或 workflow。

## 出包

网页 Actions → Run workflow；或 API：

```sh
TOKEN=$(printf "protocol=https\nhost=github.com\n\n" | git credential fill | sed -n 's/^password=//p')
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/hanley520/zwrt-builder/actions/workflows/build.yml/dispatches \
  -d '{"ref":"main","inputs":{"tag":"v0.11","prerelease":"true"}}'
```

- `tag`：Release 标签，首个验证版建议 `v0.11`。
- `prerelease`：默认 true。
- `source_sha`：可选；留空读 `SOURCE`，填了则临时覆盖（40 位 SHA，大小写均可）。

构建产物：`*-squashfs-sysupgrade.bin`、`*-initramfs.itb`、`*-config.buildinfo`、`*-*.manifest`、`SOURCE.txt`、`sha256sums`，全部平铺在 Release 页。

## 源码升级流程（重要）

1. `hanley520/ZWRT` 仅作纯上游镜像：`git fetch upstream next` 后 `git push origin FETCH_HEAD:next`（fast-forward，无自有 commit，不产生 merge 冲突）。
2. 把新的 `FETCH_HEAD` SHA 写进 `SOURCE`（40 位 SHA）。
3. 若新版本改到了 Argon 三个文件的上下文，`git apply --check patches/argon-theme.patch` 会失败：在本地源码 clone 上重做三文件改动并导出 net diff，覆盖 `patches/argon-theme.patch`；workflow 的 apply 与三处 grep 校验会兜底。
4. push builder 仓再 dispatch。上游新提交只是「可用」，不自动进包。

> 12-16 20:37 现状：`hanley520/ZWRT` 远端 next = `15f21c4a13`（上游 12-15 晚 + 12-16 早共 7 提交：PON 组播 offload、GN28L97 冷启动校准 #264、Mesh 全信道控制等）；`SOURCE` 已同步该 SHA。已实测 Argon 补丁在新基线上 `git apply --check` 干净通过（7 个提交均未碰补丁三文件），待出 v0.12。此前 v0.11 基于 `0aa12c8b8c` 构建成功（run `49549936616`，约 2h27m，两机型 + release 全绿，Release v0.11 为 prerelease）。
> v0.10 构建已取消（run `49526585419`）；旧 fork 的 v0.9 Release 已随删除消失，本地留有 2 个 sysupgrade + manifest/buildinfo + sha256sums，2 个 `initramfs.itb` 未留档，已归档到 `../.archive/zwrt-v0.9-留存-20261215/`。

Argon 校验（workflow 每次构建 `git apply patches/argon-theme.patch` 后自动执行，失败即中止）：

```sh
grep -q 'luci-static/argon' target/linux/zte/zx279133/base-files/etc/uci-defaults/99-zx279133-theme
! grep -q 'luci-theme-design' target/linux/zte/image/pon-onus.mk target/linux/zte/image/routers.mk
grep -q '^CONFIG_PACKAGE_luci-theme-argon=y$' configs/*.config
```

## 首版验收清单（v0.11 已通过）

已按 v0.11 Release 的 `.manifest` / `config.buildinfo` / `SOURCE.txt` 核对：

- `kmod-veth`、`lxc-freeze/unfreeze/ls/info/checkconfig` 在包里（12-15 补包生效）；
- `tar`、`lxc-create`、`luci-app-lxc` 在包里（tar 五项全关只留 GZIP）；
- 没有 `luci-theme-design`，主题仍是 Argon；
- `SOURCE.txt` = `Built from fork source 0aa12c8b8c92193ea0168962e795e865306f737d`；
- 两机型各 4 个文件 + `SOURCE.txt` + `sha256sums`，共 10 个 Release 资产。

LXC 机上用法与排障见 `../ZWRT-SG350H/LXC-依赖链与运行环境.md`。

## 与旧 fork workflow 的差异

| 项 | 旧（`hanley520/ZWRT`） | 新（builder） |
|---|---|---|
| 源码 | checkout 自身仓库，随 merge/push 滚动 | clone 纯上游镜像到 `SOURCE` 指定 SHA，再 `git apply patches/argon-theme.patch` |
| 触发 | `workflow_dispatch`；merge push 还会触发 ci-gate 失败 | 仅 `workflow_dispatch`，不监听 push |
| Argon | 无校验 | builder 补丁注入 + workflow 三处 grep 校验，失败即中止 |
| ccache key | `github.sha` | restore 前缀 `target+SOURCE_SHA`，key 末尾 `github.run_id`（可滚动回写） |
| Release | 旧仓 | builder 仓（`github.token`） |
| SOURCE.txt | 无 | 每机型分别产出，release job 校验一致后合并 |
