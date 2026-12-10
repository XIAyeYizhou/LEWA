# Soul·X 的 GitHub Pages 发布说明

## 为什么之前会 404

GitHub Pages 默认只把发布目录里的 **`index.html`** 当作首页。

只上传 `x-card-chat.html` 时：

- `https://你的用户名.github.io/仓库名/` 找不到 `index.html` → **404**
- 只有访问 `https://你的用户名.github.io/仓库名/x-card-chat.html` 才能打开文件

本文件夹里的 `index.html` 就是 `x-card-chat.html` 的完整副本，专用于发布。页面主体是单文件，图标、manifest 和 Service Worker 只用于“添加到手机桌面”，缺少它们页面也能正常聊天。

---

## 方案一：新建一个专用仓库（推荐，最不容易出错）

1. 在 GitHub 新建一个 **Public** 仓库，例如 `x-card-chat`。
2. 上传本文件夹里的：
   - `index.html`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
   - `manifest.webmanifest`
   - `sw.js`
   - `.nojekyll`（可选，但建议一起上传）
3. 进入仓库 **Settings → Pages**：
   - Source：**Deploy from a branch**
   - Branch：**main**
   - Folder：**/(root)**
4. 保存，等待 1–3 分钟。
5. 打开：`https://你的用户名.github.io/x-card-chat/`

注意：上传的是 `index.html` **文件本身**，不要在仓库里再套一层 `x-card-pages` 文件夹，否则首页会变成 `/x-card-pages/`。

---

## 方案二：放进已有仓库，但不想覆盖原来的首页

如果仓库根目录已经有一个别的 `index.html`：

1. 在仓库根目录新建文件夹 `x-card-chat`
2. 把本文件夹里的 `index.html`、全部图标、`manifest.webmanifest`、`sw.js` 和 `.nojekyll` 上传到 `x-card-chat/` 里面
3. 访问：`https://你的用户名.github.io/仓库名/x-card-chat/`

这样原来的根首页不会被覆盖。

---

## 方案三：Pages 发布目录选的是 `/docs`

把本文件夹里的 `index.html` 放到仓库的 `docs/` 下（覆盖 `docs/index.html`），
Pages 的 Folder 保持 **/docs**，访问仓库根地址即可。

如果 `docs/index.html` 已经是别的页面，就在 `docs/` 下新建 `x-card-chat/index.html`，
然后访问 `https://你的用户名.github.io/仓库名/x-card-chat/`。

---

## 仍然 404 时按顺序检查

1. 发布目录里是否真的有 **`index.html`**（小写，不是 `index.HTML`、`index.html.txt`）。
2. 访问的是不是 `https://用户名.github.io/仓库名/`，而不是 `github.com/.../blob/...` 的代码页面。
3. 仓库是否是 **Public**；免费账号无法给私有仓库开启 Pages。
4. Settings → Pages 的 Branch / Folder 是否和文件实际位置一致。
5. 刚点 Save 不会立刻生效，等 1–3 分钟并刷新。
6. 上传后文件是否被放进子文件夹，例如 `x-card-pages/index.html`，此时根地址仍然没有首页。
7. 在 **Actions** 里查看 Pages 部署是否失败。

---

## 添加到手机桌面

页面已经带好：

- `manifest.webmanifest`
- `icon-192.png`
- `icon-512.png`
- `apple-touch-icon.png`
- `sw.js`（只用于满足安装条件，不缓存页面）

**iPhone / iPad**：用 Safari 打开网址 → 分享 → **添加到主屏幕**。

**Android Chrome**：打开网址 → 菜单 → **添加到主屏幕 / 安装应用**。

如果只上传 `index.html`，聊天仍能用，但桌面图标会缺失。

---

## 更新页面

以后改了 `x-card-chat.html`，重新同步发布目录：

```powershell
Copy-Item -LiteralPath .\x-card-chat.html -Destination .\x-card-pages\index.html -Force
Copy-Item -LiteralPath .\icon-192.png,.\icon-512.png,.\apple-touch-icon.png,.\manifest.webmanifest,.\sw.js -Destination .\x-card-pages -Force
```

然后重新上传 `x-card-pages` 里的文件。
