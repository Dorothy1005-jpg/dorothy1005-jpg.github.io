# Xinyu Li

Bilingual academic homepage based on [PRISM](https://github.com/xyjoey/PRISM) v1.3.4 (c19565c). The original MIT license is included.

## 本地预览

使用 Node.js 22，在这个目录依次运行 `npm ci --ignore-scripts` 和 `npm run dev`，访问 http://localhost:3000 。运行 `npm run build` 会将静态网站写入 out 目录。

## 修改内容

- 英文在 content，中文在 content_zh。bio.md 是简介，experience.toml、projects.toml、honors.toml、campus.toml 对应四个栏目。
- 在两份 config.toml 里更新 last_updated。GitHub 和 LinkedIn 链接在两份配置的 [social] 下。
- 要换头像，把正方形照片放到 public 目录，并修改两份配置的 avatar 字段。mark.svg 可继续作为网站图标。

## GitHub Pages

本项目按个人站点根路径配置。将本目录的内容（包括隐藏的 .github 文件夹）提交到名为 `dorothy1005-jpg.github.io` 的仓库 main 分支。在 Settings → Pages → Build and deployment 选择 GitHub Actions，在 Actions 中手动运行 Deploy PRISM to GitHub Pages。之后每次推送到 main 都会自动构建。发布前请核对中英文内容。若已有同名仓库，先检查现有站点并合并改动。
