# 一辉博客 · yh（GitHub Pages 版）

单文件静态博客：`index.html` 自带样式、脚本、动态背景与本地存储，不依赖后端。

## 上传步骤

1. https://github.com/new → Repository name 填 `yh-blog` → 选 **Public** → Create repository
2. 仓库页 **Add file → Upload files** → 拖入 `index.html` → Commit changes
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**，目录 **/(root)** → Save
4. 约 1 分钟后访问 `https://<用户名>.github.io/yh-blog/`

想用根域名 `https://<用户名>.github.io/`：仓库名改成 `<用户名>.github.io`，重做第 2、3 步。

## 注意

内容存在浏览器本地（localStorage / IndexedDB）；换设备前用「板块与内容 → 备份与迁移」导出 JSON。音频和相册图片不进备份。
