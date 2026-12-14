Stage 3 素材说明（全部已内嵌，本目录已清空）
==============================================

index.html 一个文件就是完整作品（约 34.3 MB）：
  · 生日快乐 BGM        Web Audio 实时合成（零素材）
  · IU《Someday》       内嵌 base64（AAC 112k，3:39）
  · 视频 1（婉拒分支）   内嵌 base64（720p / 35s / 4.0 MB → base64 5.3 MB）
  · 视频 2（收下分支）   内嵌 base64（720p / 3:00 / 18.7 MB → base64 24.9 MB）

所以本目录不需要任何文件，上传/发布只传 index.html（+ .nojekyll 若用 GitHub Pages）。

想换素材怎么办
--------------
1) 换视频：把新文件转 base64，替换 index.html 末尾
   <script type="text/plain" id="video1B64">…</script>（或 video2B64）的内容；
   或改 VIDEO_CONFIG.branchA.src 为 'assets/xxx.mp4'，把文件放进 assets/（走外链，HTML 立刻瘦回去）。
2) 换歌：同理替换 id="somedayB64"，或改 CONFIG.music.stage3Song.sources。

已知代价（自己心里有数）
------------------------
· 首次打开要下完 34.3 MB 才有画面，4G 上约 30–90 秒，务必让她连 WiFi。
· iOS Safari / 微信内核需一次性把 base64 解成 Blob（约 25 MB 内存峰值），iPhone 15 没问题，
  老机型或微信里可能偏吃力。
· GitHub Pages 单文件上限 100 MB，34.3 MB 通过；gzip 对 base64 里的已压缩音视频几乎无效。
