# 待向上游提交的 issue 草稿（尚未提交）

> 本文件随公开 fork 的 `fix/cdn-host-rewrite` 维护分支一起提供。上游目前限制非 collaborator 创建 issue、评论和 PR，所以这是**待提交的草稿，尚未发布到上游**。权限恢复后，在 https://github.com/bggRGjQaUbCoE/PiliPlus/issues/new/choose 选择 Bug 反馈并粘贴以下内容。

## 标题

[Bug] getCdnUrl 重写 CDN 时保留原中转端口，显式 :4483 仍连接新镜像主机的错误端口

## 正文

### 检查清单

- [x] 搜索了历史 issue，未发现同一端口问题的报告。
- [x] 已基于当前 `main`（`72422c2`）复核，而非仅依据旧版本。
- [x] 已排除网络因素：问题是确定性的 URL 重写逻辑，最小 Dart 回归可复现。

说明：这是**代码审查和隔离回归测试**报告，不是真机播放投诉。报告者未声称在真实设备上观察到了网络故障。

### 问题位置

`lib/utils/video_utils.dart` → `VideoUtils.getCdnUrl`

### 现象

旧逻辑在切换到镜像 CDN 时使用 `uri.replace(host: ...)`。Dart 的 `Uri.replace` 只改 host 会保留原 URL 的显式端口，所以原中转站 URL 的端口会被错误地带到目标镜像。

例如普通镜像 URL：

```text
输入：https://upos-sz-mirrorcosov.bilivideo.com:4483/upgcxcode/01/video.m4s?os=cosovbv&upsig=cosov%2Bsignature&x=one%2Btwo
选择 ali CDN 后的实际结果：https://upos-sz-mirrorali.bilivideo.com:4483/upgcxcode/01/video.m4s?os=cosovbv&upsig=cosov%2Bsignature&x=one%2Btwo
期望：https://upos-sz-mirrorali.bilivideo.com/upgcxcode/01/video.m4s?os=cosovbv&upsig=cosov%2Bsignature&x=one%2Btwo
```

路径、查询参数和签名应该保留，但 `:4483` 原本属于源中转主机，目标镜像主机不提供该端口。

`os=mcdn` 的短链接尾部在进入 `mcdnUpgcxcode` 改写分支时也有同类端口残留。另外，选择 `backupUrl` 时新的 `mcdnUpgcxcode` 分支仍会改写主机；其他 URL 在备份服务下是原样返回的，这里的行为也不一致。

### 最小验证

使用真实源码中的 URL 重写逻辑制作隔离 Dart harness：

- 修复前：9 通过、3 失败；失败对应显式端口被保留、备份 URL 仍被改写。
- 修复后：12 通过、0 失败；覆盖带端口镜像、带端口 `mcdnUpgcxcode`、路径/查询/签名保持、备份原样返回，以及 Akamai 主机名精确匹配。
- `dart format` 与 `git diff --check` 通过。

完整工程 `flutter test` 在报告环境中受既有依赖编译问题阻断（`material_ui 1.14.0` 与 Flutter 3.50.3 不兼容），所以这里仅声明隔离回归结果；真实 Windows/Android 播放验收尚未完成。

### 补丁

公开分支 `fix/cdn-host-rewrite` 基于 `72422c2`。其中代码修复有 2 个提交，仅改 2 个源码/测试文件（+65/-12）；分支另有一个文档提交，将分支说明写入 README 并加入本报告，不改变程序行为。

- 分支：https://github.com/Laser555999/PiliPlus/tree/fix/cdn-host-rewrite
- 比较 / 创建 PR：https://github.com/bggRGjQaUbCoE/PiliPlus/compare/main...Laser555999:fix/cdn-host-rewrite
- `56eb057` `fix: drop relay port when rewriting CDN hosts`
- `3350a7a` `test: cover relay port rewriting for CDN URLs`

修复将 scheme、host、默认端口作为一组重写，并让备份 CDN 原样返回该分支；不改变查询内容。代码提交均带 DCO `Signed-off-by`，使用公开 noreply 作者身份。若维护者更希望拆分备份行为调整，修复与测试可分别审阅。

### 与其他问题的关系

- #3242 讨论同一函数对 Akamai 签名和无效证书主机的处理；本报告是显式中转端口的独立问题，不建议在 #3242 混入无关内容。
- 当前上游 `main` 的 SponsorBlock 默认服务器与 HTTP/1.1 回退已分别由 `e80cf06`、`0a095bd` 处理，本报告不重复提交该部分。

---

## 当前提交障碍（给维护者/用户，不粘贴到 issue 正文）

截至 2026-12-23 23:28（UTC+8），仓库交互限制为 **collaborators only**。浏览器实际状态：

- Issues 页 New issue 按钮禁用，提示 `Issue creation is restricted in this repository.`；Bug 模板显示 `An owner of this repository has limited the ability to create an issue to users that are collaborators on this repository.`
- 相关 issue #3242 底部评论框被锁：`An owner of this repository has limited the ability to comment to users that are collaborators on this repository.`
- PR compare 页面显示 `Able to merge`，但提示 `An owner of this repository has limited the ability to open a pull request to users that are collaborators on this repository.`，没有可见的创建表单。
- 上游未声明邮件或其他外部联系渠道（README 无联系方式，Discussions/Wiki 未启用）。

这些是 GitHub 对当前账号的权限提示。不要通过无关仓库、其他用户账号、伪造身份或垃圾评论绕过。权限解除后可按本页草稿提交；如果仓库 owner 主动取用公开分支，则无需额外操作。
