# CM施工中

这是 `ChihMo002344.github.io` 的 Hexo 源码仓库。

- `source` 分支：Hexo 源码、文章、图片和 PDF，日常只需修改这里。
- `main` 分支：GitHub Pages 实际发布的生成结果，**不要手工修改**。
- 推送到 `source` 后，GitHub Actions 会自动构建并把 `public/` 发布到 `main`。
- 当前 `main` 的历史内容来自旧站的生成页面；重建前的站点另存为 tag `backup/generated-site-2026-12-29`。
- 主题 ParticleX 2.8.1 已作为 `themes/particlex` 纳入仓库管理。

## 本地构建

需要 Node.js 20 或更高版本（CI 使用 Node.js 24）。

```bash
npm ci --ignore-scripts
npm run build
npm run server
```

Windows PowerShell 如果禁止运行 `npm.ps1`，可以把 `npm` 换成 `npm.cmd`。

## 新增文章

```bash
npx hexo new "文章标题"
```

文章写在 `source/_posts/`。分类和标签使用 Front-Matter：

```yaml
---
title: 文章标题
date: 2026-12-29
categories:
  - 理论力学（甲）
tags:
  - 示例
---
```

## 添加 PDF 资源

将文件放到 `source/pdf/`，构建后会出现在 `/pdf/`。当前课程资料：

- `source/pdf/theoretical-mechanics-notes.pdf`
- 在线地址：`/pdf/theoretical-mechanics-notes.pdf`

文章内的预览框使用 `data-src`，主题的 `main.js` 会在页面 `load` 后再设置 `src`，避免大 PDF 阻塞页面 LOADING。示例见 `source/_posts/theoretical-mechanics-notes.md`。

## 文章加密

- 新文章按 ParticleX 原有方式在 Front-Matter 写 `secret` 即可；构建时会生成 AES 密文。
- 旧站迁移的两篇文章只保留了原密文和摘要，没有原始密码，因此在 Front-Matter 中使用：
  - `encrypted`：原站 `data-encrypted` 密文；
  - `shasum`：原站 `data-shasum`。
- 为兼容旧文章，`themes/particlex` 的模板已增加对上面两个字段的支持，新文章的 `secret` 流程不变。

## 旧站恢复范围

重建基于旧公开站的生成页面，已保留所有公开路由、正文可见内容、图片、分类/标签和加密文章密文。未被公开到旧站的草稿、私密文章和原始提交历史无法恢复。
