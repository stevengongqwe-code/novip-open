# 安全说明与隐私边界

## 核心架构边界

- **纯浏览器本地优先**：NOVIP 绝大部分文档、图片、PDF、表格与校园计算工具均在用户浏览器本地运行，不向后台上传文件正文。
- **可选边缘网关（`edge-functions/api/ai/chat.js`）**：AI 助手代理仅接收显式同域或 `.novip.site` / 本地开发来源请求，具备 IP 限流与 `model` 参数格式校验；服务端密钥仅由环境变量注入，不在代码库硬编码。
- **可选 Office 保真后端（`backend/service.py`）**：默认不在公开静态站点启用；若自行部署，服务端拒绝加密文档、宏、`ActiveX`、嵌入对象、`<!DOCTYPE` / `<!ENTITY` XML 实体及外部链接，并在独立临时目录中以受限资源沙箱调用 LibreOffice。

## 请勿提交的内容

- 真实 API Key（如 `GEMINI_API_KEY`）、部署 Token、私钥或证书
- `.env*`、个人测试文件或未脱敏的日志导出

仓库已启用 `.gitleaks.toml` 与 GitHub Actions Secret Scan 门禁，本地可使用 `npm run security:pre-commit` 或 `npm run security:scan` 执行检测。

## 漏洞反馈

如发现潜在安全风险（如跨域策略绕过、XSS、边缘函数或后端解析问题），请通过 GitHub 仓库的私密安全通告（Private Vulnerability Reporting）联系维护者，**请勿在公开 Issue 中直接披露可利用 Payload 或真实凭据**。
