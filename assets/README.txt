Stage 3 素材说明（Gitee Pages 托管版）
=====================================
index.html ~4.2 MB，内嵌：
  · 生日快乐 BGM    Web Audio 实时合成（无外部文件）
  · IU《Someday》   内嵌 base64（3:39 / ~3MB m4a）—— 唯一仍需解码的内嵌大载荷
  · 视频 1 内嵌 base64 载荷已删除（旧版遗留，现改用外链）

视频改为 Gitee 国内直连托管（assets/*.mp4），不走内嵌 blob —— 绕开 iOS Safari
对大 blob 视频的兼容坑，也去掉了对 VPN 的依赖。

分支（点婉拒 / 没点过）：
  · 分支 A（点过「先婉拒一下」）→ assets/video1.mp4（凑企鹅短片，35s / 480p / 2.7MB）
  · 分支 B（没点过，直接收下）→ assets/video2.mp4（Go Again MV，3:00 / 360p / 5.5MB）

两个 mp4 都是 H.264 / yuv420p / AAC 单声道 / +faststart，全片解码校验通过，iPhone Safari 兼容。
《Someday》走内嵌 base64→Blob→Web Audio，桌面浏览器实测可正常播放；
移动端若在自动播放策略下放不出来，需在用户手势里调 Song.tryStart() 重试。

Gitee 部署：仓库需公开 + 账号实名认证，开 Gitee Pages 后按提示启动。
每次改完代码要回 Pages 页面点一次「更新」才会同步。
