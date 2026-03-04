# GitHub Pages Portfolio

一个可直接部署到 GitHub Pages 的静态个人网站模板。

## 本地预览

直接双击 `index.html` 即可，或在目录中启动本地服务：

```bash
cd github-pages-portfolio
python3 -m http.server 8080
```

打开 http://localhost:8080

## 部署到 GitHub Pages

1. 创建一个新仓库，例如：`my-portfolio`。
2. 把本目录文件推送到该仓库根目录。
3. 进入 GitHub 仓库 `Settings` -> `Pages`。
4. `Build and deployment` 选择：
   - Source: `Deploy from a branch`
   - Branch: `main` + `/root`
5. 保存后等待 1-2 分钟，访问：
   - `https://<你的用户名>.github.io/my-portfolio/`

如果仓库名是 `<你的用户名>.github.io`，访问地址就是：
`https://<你的用户名>.github.io/`

## 快速个性化

- `index.html`
  - 改标题、项目卡片、邮箱、GitHub 链接
- `styles.css`
  - 在 `:root` 中调整配色
- `script.js`
  - 可删掉 tilt 逻辑改成更克制的交互
