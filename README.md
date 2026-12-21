# NOVIP · 大学生免费工具箱

**大学生，别花冤枉钱。**

[在线体验 NOVIP](https://novip.site) · [构建说明](docs/BUILD.md) · [安全说明](SECURITY.md) · [贡献指南](CONTRIBUTING.md)

**常用场景专题（线上站）**：[PDF 合并与打印](https://novip.site/guides/hub-pdf) · [报名证件照压缩](https://novip.site/guides/hub-photo) · [论文排版与参考文献](https://novip.site/guides/hub-thesis) · [期末备考与算分](https://novip.site/guides/hub-exam)

NOVIP 是面向大学生日常学习与校园生活的免费工具站（NOVIP 2.0 公开源码快照），基于 **React / TypeScript / Vite**。主打 **无需强制登录、不加下载水印、尽量在浏览器本地完成文件处理**。

> **版本与站点说明：** 当前仓库源码 `src/tools/registry.ts` 共注册了 **74 个入口**（包含 **72 个 `/tools/*` 工具页**、`/nav` 大学生导航与 `/verify` 体检门户）。生产站点可能因手动部署及 CDN 缓存存在时间差，**源码合并并不等同于 `novip.site` 已自动更新**。

---

## 核心功能矩阵

| 分类 | 代表工具与能力 | 处理方式 |
|---|---|---|
| **文件与 PDF** | PDF 合并/拆分、压缩、裁剪、加页码/水印、元数据清理、Word/PPT/图片互转、PPTX 瘦身与图片提取、批量文件整理 | 浏览器本地处理为主（Optional LibreOffice 后端独立部署） |
| **图片与报名** | 一寸/二寸报名照、证件照体检诊断、纯端侧换底色、图片精准压缩到指定 KB、A4 证件拼版、长图拼接、图片防盗水印、扫描件增强、批量 OCR | 浏览器 Canvas / Tesseract.js 本地处理 |
| **学习与写作** | 手写模拟生成、课程表排课与 ICS 导出、请假理由助手、开题/答辩 PPT 大纲生成、论文格式检查、GB/T 7714 参考文献排版、Mermaid 流程图 | 浏览器本地引擎 |
| **校园计算** | GPA 与平时分反推、保研综测、考研估分、宿舍电费/限电、实习个税、助学贷款、班费与 AA 分账、体测成绩、考试倒计时 | 纯前端计算 |
| **开发者与效率** | 开发者编码/哈希工具箱、时间戳转换、文本整理、二维码生成与解码、网页转 Android APK 工程、大学生官方导航、功能许愿池 | 纯前端 + 可选 EdgeOne AI 代理 |

实际可用功能和处理边界以每个工具页面的说明为准。部分在线或 AI 功能可能需要网络；请勿将“多数文件功能本地处理”误解为所有服务均完全离线运行。

---

## 真机尺寸截图（网页原生截图）

以下图片由 Playwright + Chromium 在公开网站上采集；分别采用电脑 **3200×2000** 和手机 **1170×2532** 分辨率，均不是生成式 AI 绘制的界面。

<p>
  <img src="docs/screenshots/desktop-home.png" alt="NOVIP 桌面首页" width="620" />
  <img src="docs/screenshots/mobile-timetable.png" alt="NOVIP 手机课程表" width="240" />
</p>

<details>
<summary>查看更多桌面与移动端实机截图</summary>

- [桌面端：PDF 处理工具](docs/screenshots/desktop-pdf.png)
- [桌面端：大学课程表](docs/screenshots/desktop-timetable.png)
- [桌面端：成绩与 GPA 计算](docs/screenshots/desktop-grades.png)
- [桌面端：报名照制作](docs/screenshots/desktop-photo.png)
- [移动端：成绩与 GPA 计算](docs/screenshots/mobile-grades.png)
- [移动端：PDF 处理工具](docs/screenshots/mobile-pdf.png)
- [移动端：报名照制作](docs/screenshots/mobile-photo.png)
- [截图采集与复现说明](docs/SHOWCASE-SCREENSHOTS.md)

</details>

---

## 技术栈与架构概览

| 层级 | 核心技术 | 说明 |
|---|---|---|
| **前端框架** | React 19、TypeScript 5、Vite 6 | 路由按需拆包，内置 ES5 启动兜底保护（`index.html`） |
| **端侧引擎** | `pdfjs-dist`、`pdf-lib`、`@pdfme/*`、`tesseract.js`、`xlsx`、`docx`、`pptxgenjs`、`jspdf`、`mermaid` | PDF 渲染/编辑、OCR、表格与 Office 生成均在端侧运行 |
| **边缘函数（可选）** | EdgeOne Pages Functions（`edge-functions/api/`） | 提供同域限流 AI 对话代理与匿名轻量统计聚合 |
| **保真后端（可选）** | FastAPI + LibreOffice（`backend/`） | 独立容器化转换服务，含宏/外部实体/DDE 拦截与资源限制 |
| **质量门禁** | Node `--test`、ESLint 10、`tsc -b`、Gitleaks、SEO 预渲染校验 | 覆盖单元测试、Edge 函数测试、构建及深链 SEO 校验 |

### 目录结构

```text
novip-open/
├── src/
│   ├── App.tsx                  # 主应用壳与路由分发
│   ├── tools/                   # 70+ 工具页面与 *-core.ts 纯逻辑模块
│   ├── features/id-photo/       # 报名照裁剪、换底与体检核心
│   ├── conversion/              # PDF / Office / 图片转换引擎
│   ├── i18n/                    # 中英双语支持
│   ├── analytics/               # 隐私友好本地与匿名统计模块
│   └── motion/                  # 动效原语与无障碍交互组件
├── edge-functions/api/          # 可选 EdgeOne 边缘接口（AI 代理 / 统计）
├── backend/                     # 可选 FastAPI + LibreOffice 容器化保真服务
├── scripts/                     # 资源恢复、OCR/PDF.js 准备、SEO 生成与校验脚本
├── tests/                       # Node 原生测试套件（*.test.ts / analytics.test.mjs）
└── docs/                        # 构建指南、功能矩阵、验收文档与实机截图
```

---

## 快速启动与验证

### 1. 仅拉取构建必需的 `xlsx` 并运行开发/测试

```bash
git clone https://github.com/stevengongqwe-code/novip-open.git
cd novip-open
node scripts/recover-assets.mjs --only=vendor
npm ci
npm run dev
```

### 2. 运行全套工程检查（与 GitHub Actions CI 对齐）

```bash
npm run typecheck
npm run lint
npm test
npm run test:analytics
node scripts/prepare-pdfjs.mjs
npm run build
npm run verify:seo
python3 -m py_compile backend/service.py
```

> **资产回收说明：** 部分第三方资产和品牌素材未提交到仓库（`package.json` 通过 `file:vendor/xlsx-0.20.3.tgz` 引用 SheetJS，而生产字体、Logo、作者二维码需通过 `node scripts/recover-assets.mjs` 从白名单源按 `package-lock.json` 的 `sha512` 校验回收），因此**直接运行 `npm ci` 会失败**。完整静态构建与发布门禁（`node scripts/verify-build.mjs dist`）流程请参阅 [docs/BUILD.md](docs/BUILD.md)。

---

## 隐私、安全和部署

- 文件处理默认优先使用浏览器本地能力；上传文件前请阅读对应工具页面的隐私说明。
- 本仓库是**不含历史提交的源码快照**：线上生产站点的部署配置、CI 部署凭据与开发历史保留在私有开发仓中，本仓库不直接触发生产部署。部署到自有托管环境请参见 [docs/BUILD.md](docs/BUILD.md) 与 [backend/README.md](backend/README.md)。
- 安全边界与漏洞反馈请查看 [SECURITY.md](SECURITY.md)。

## License

本项目应用代码采用 [MIT License](LICENSE) 开源。`public/fonts/` 下的字体二进制文件按 SIL OFL 1.1 等各自协议单独许可，第三方组件许可清单见 [public/third-party-notices.txt](public/third-party-notices.txt) 与 [public/fonts/NOTICE.txt](public/fonts/NOTICE.txt)。

---

如果 NOVIP 对你有帮助，欢迎给公开源码仓库一个 **Star**，或通过 [CONTRIBUTING.md](CONTRIBUTING.md) 提交改进与需求建议。
