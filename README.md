# 以图搜图标题对比 · GitHub Pages V1.2.1

- index.html：V1.2.1 初版正式版（默认首页）
- enhanced.html：V1.2.1 增强思路版

## 发布设置

在 GitHub 仓库的 Settings → Pages 中选择 Deploy from a branch，分支选择 main，目录选择 /(root)。

## 使用说明

页面只在访问者自己的浏览器中处理上传的 Excel。仓库中不包含业务 Excel、图片文件或 API 密钥。启用 Google 翻译时，标题会发送到 Google Cloud Translation；图片按表格中的原始 URL 在线读取。Excel 解析库与图片特征模型需要访问其 CDN/模型托管服务。
