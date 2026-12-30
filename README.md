# 小鲸鱼阅读器 · 在线版

自己导入 PDF / HTML，自动记页，iPad 横屏双页、竖屏单页。纯静态（pdf.js 在浏览器里渲染），挂在 GitHub Pages 上，任何设备打开网址就能用。

- 书架：「＋ 导入」选文件（或把文件拖进页面）。导入的书存在当前浏览器的 IndexedDB 里，只在这台设备可见。
- 云端书架：点 ☁ 填 GitHub Token →「上传本机书」把书传进本仓库 `books/` 与 `library.json`，所有设备打开本站即可看到云端书。
- 阅读进度、书签按设备记在 localStorage（`wr:meta` / `wr:last`）。

数据：`books/`（PDF/HTML）、`covers/`（封面 jpg）、`library.json`（书单）。
