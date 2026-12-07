# 贡献指南

感谢关注 **NOVIP 2.0** 开源代码快照。欢迎围绕工具缺陷修复、边界校验、单测补充与无障碍/移动端兼容性改进提交 Pull Request。

## 本地开发环境

- **Node.js**：20+（CI 与本地已验证 v22）
- **Python**：3.10+（仅修改或检查 `backend/` 时需要）

快速安装依赖与校验：

```bash
node scripts/recover-assets.mjs --only=vendor
npm ci
npm run typecheck
npm run lint
npm test
npm run test:analytics
```

如需验证完整静态构建与 SEO 预渲染产物：

```bash
node scripts/prepare-pdfjs.mjs
npm run build
npm run verify:seo
```

> 若需要同步完整字体与品牌静态素材进行全包发布校验，请参见 [docs/BUILD.md](docs/BUILD.md)。

## 提交规范

1. 从 `main` 切出独立分支（如 `fix/...`、`feat/...`、`chore/...`），勿直接向主分支强推。
2. 保持改动范围聚焦，不引入未讨论的重型依赖或改变项目免登录/本地优先的定位。
3. 严禁提交任何 `.env`、真实 API Key、Token、私钥或个人隐私数据；提交前可运行 `npm run security:pre-commit` 自检。
4. 确保 `npm run typecheck`、`npm run lint`、`npm test` 与 `npm run build && npm run verify:seo` 全部通过。
