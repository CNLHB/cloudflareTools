# DevBox · 个人工具箱 Demo

基于 **Vite 8 + Vue 3** 的纯前端个人工具站，可直接部署到 Cloudflare Pages。

## 内置工具

- JSON 格式化 / 压缩 / 校验
- Base64 编解码（支持中文）
- URL 编解码
- 时间戳 ↔ 日期互转
- UUID 批量生成
- 随机强密码生成
- SHA-1/256/384/512 摘要
- 正则表达式测试与高亮
- 文本统计
- 颜色 HEX/RGB/HSL 转换

## 本地开发

```bash
npm install
npm run dev      # 本地预览
npm run build    # 构建，产物在 dist/
```

## 部署到 Cloudflare Pages

### 方式一：控制台（Git 集成）

1. 将仓库推送到 GitHub / GitLab
2. 进入 Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git
3. 构建设置选择框架预设 **Vite**，即：
   - Build command: `npm run build`
   - Build output directory: `dist`

### 方式二：Wrangler CLI

```bash
npm i -D wrangler
npx wrangler login
npx wrangler pages deploy dist
```

> `public/_headers` 已配置静态资源长缓存，部署后自动生效。
