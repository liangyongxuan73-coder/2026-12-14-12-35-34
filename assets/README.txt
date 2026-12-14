Stage 3 素材说明（Gitee Pages 托管版）
=====================================
index.html ~9.5 MB，内嵌：
  · 生日快乐 BGM    Web Audio 实时合成（无外部文件）
  · IU《Someday》   内嵌 base64（3:39）—— 这个仍是内嵌，不依赖 assets
  · 视频 1 内嵌 base64 载荷（旧版遗留，现改用外链，可删瘦身）

视频改为 Gitee 国内直连托管（assets/*.mp4），不走内嵌 blob —— 绕开 iOS Safari
对大 blob 视频的兼容坑，也去掉了对 VPN 的依赖。

分支（点婉拒 / 没点过）：
  · 分支 A（点过「先婉拒一下」）→ assets/video1.mp4（凑企鹅短片，35s / 720p / 4.0MB）
  · 分支 B（没点过，直接收下）→ assets/video2.mp4（Go Again MV，3:00 / 720p / 21MB）

两个 mp4 都是 H.264 High@L3.1 / yuv420p / AAC / +faststart，iPhone 15 Safari 兼容。

Gitee 部署：仓库需公开 + 账号实名认证，开 Gitee Pages 后按提示启动。
每次改完代码要回 Pages 页面点一次「更新」才会同步。
