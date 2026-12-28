# NOVIP（No VIP）· 大学生免费工具箱

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25662981.svg)](https://doi.org/10.5281/zenodo.25662981)

**大学生，别花冤枉钱。**

[在线体验 NOVIP](https://novip.site) · [英文版](https://novip.site/en) · [安全与联网边界](https://novip.site/security) · [关于与常见问题](https://novip.site/about) · [构建说明](docs/BUILD.md) · [安全说明](SECURITY.md) · [贡献指南](CONTRIBUTING.md)

**王牌工具直达**：[PDF 压缩](https://novip.site/tools/pdf-compress?utm_source=github-readme) · [PDF 合并拆分](https://novip.site/tools/pdf-merge-split?utm_source=github-readme) · [证件照制作](https://novip.site/tools/id-photo?utm_source=github-readme) · [期末成绩反推](https://novip.site/tools/grades?utm_source=github-readme)

**常用场景专题（线上站）**：[PDF 合并与打印](https://novip.site/guides/hub-pdf) · [报名证件照压缩](https://novip.site/guides/hub-photo) · [论文排版与参考文献](https://novip.site/guides/hub-thesis) · [期末备考与算分](https://novip.site/guides/hub-exam)

NOVIP 是由 **龚锐恺（stevengong）** 创立与维护的大学生免费在线工具平台（覆盖 Web、Android 与微信小程序），基于 **React / TypeScript / Vite**。线上站 `novip.site` 目前提供 **约 100 个** 免费、免登录、无水印的常用工具，文件内容默认在浏览器内存中本地处理。

> **名称消歧**：NOVIP（`novip.site`）是面向大学生的免费在线实用工具箱，**不是同名服装潮牌，也不是旧版视频解析、破解或去广告软件**。
>
> **版本与站点说明**：本仓库（`novip-open`）为不含历史提交的公开源码快照（当前快照 `src/tools/registry.ts` 注册了 74 个入口，含 72 个 `/tools/*` 工具页、`/nav` 与 `/verify`）。生产站点 `novip.site` 已持续迭代至约 100 个工具；源码合并并不等同于线上站自动更新。

---

## 核心功能矩阵（线上常用入口）

| 分类 | 代表工具与线上路径 | 处理方式 |
|---|---|---|
| **文件与 PDF** | PDF 合并/拆分（`/tools/pdf-merge-split`）、压缩（`/tools/pdf-compress`）、课件拼版（`/tools/pdf-nup`）、PDF 转 Word（`/tools/pdf-to-word`）、PPTX 图片瘦身（`/tools/ppt-slim`）、PPT 图片提取（`/tools/ppt-extract`） | 浏览器本地处理（可选 `VITE_OFFICE_API_URL` 在线上站未配置） |
| **图片与报名** | 证件照改底色/体检（`/tools/id-photo`）、图片精准压缩至目标 KB（`/tools/image-compress`）、AI 超清修复（`/tools/ai-upscaler`）、A4 证件拼版、批量 OCR（`/tools/ocr`） | 浏览器 Canvas / WASM / ONNX 本地推理，原图不上传 |
| **学习与写作** | 手写模拟生成、课程表与 ICS 导出、答辩 PPT 大纲生成、DOCX 格式检查、GB/T 7714 参考文献格式化（`/tools/references`）、流程图 | 浏览器本地引擎 |
| **校园计算** | 期末成绩反推与 GPA（`/tools/grades`，内置 5 种常见分制）、四六级估分、宿舍限电、实习个税、助学贷款、班费与 AA 分账、体测成绩 | 纯前端计算，不上传成绩 |
| **表格与开发者** | Excel 按表头合并（`/tools/sheets`）、按列拆表（`/tools/excel-split`）、JSON/SQL 互转、新机验机（`/tools/device-check`）、网页转 APK 模板打包 | 纯前端本地处理（`web-to-apk` 需下载同源模板） |

## 如实说明：什么是本地，什么会联网

完整说明见 [novip.site/security](https://novip.site/security) ：

- **不上传用户文件内容**：文档、照片、表格、文本与成绩试算在当前浏览器标签页内存中处理并导出；免登录、无下载水印。
- **会发起网络请求的场景**：
  1. 首次打开页面加载脚本、样式、字体（`/fonts/`）、Web 转 APK 模板（约 128 KB）以及主动点击「加载示例」时的示例文件（`/samples/`）；
  2. **本地冷启动抓包已验证**（2026-12-22，未产生外域请求，仅下载同源静态运行库/模型）：
     - `/tools/ocr`：下载 `/ocr/worker.min.js`、`tesseract-core-simd-lstm.wasm.js` 与 `chi_sim`/`eng` 语言包；
     - `/tools/ai-upscaler`（2× 示例）：下载 `/ai-upscaler/ort/` 与 `2x-nomos-compact-fp16.onnx`；
     - `/tools/id-photo`（蓝底抠图）：下载 `/ai-upscaler/ort/` 与 `modnet-portrait-fp16.onnx`；
     - `/tools/pdf-to-word`（单栏通知示例）：仅下载示例 PDF，无外域上传；
     - 注：同源缺失时的 GitHub Releases 回落路径与 PDF 复杂字库/扫描件 OCR 分支为源码核实，本次未触发。
  3. 匿名访问统计（`/api/analytics/collect`）：仅上报事件类型、白名单工具 ID、脱敏路径、服务端 HMAC 哈希访客标识及白名单错误类别（`input`/`network`/`app`），**不含文件名、表单输入或文件内容**；遵守 DNT/GPC，可在 `/stats` 关闭。
- **离线边界**：Web 版 `sw.js` 仅在 HTTPS 下注册，安装时只预缓存 manifest 与 3 个 logo，导航时仅缓存首页 `/index.html`，**不会预缓存全部工具、字体、OCR 或 AI 模型**；完整离线请使用 Android 离线版。
- **重要提醒**：涉及学号前导零（Excel 合并前先设文本列、合并后抽查）、GPA、论文格式、税务和官方证件照审核的结果，提交前请保留原件并对照官方规则人工核对。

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
| **前端框架** | React 19、TypeScript 5、Vite 6 | 路由与语言包按需拆包，内置 ES5 启动兜底保护（`index.html`） |
| **端侧引擎** | `pdfjs-dist`、`pdf-lib`、`tesseract.js`、`onnxruntime-web`、`xlsx`、`docx`、`pptxgenjs`、`jspdf`、`mermaid` | PDF 渲染/编辑、OCR、ONNX 推理、表格与 Office 生成均在端侧运行 |
| **边缘函数（可选）** | EdgeOne Pages Functions（`edge-functions/api/`） | 匿名轻量统计聚合、社群配置与小程序合规校验接口（Web 端不调用合规校验） |
| **保真后端（可选）** | FastAPI + LibreOffice（`backend/`） | 独立容器化转换服务（生产站未启用），含宏/外部实体/DDE 拦截与资源限制 |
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
├── edge-functions/api/          # 可选 EdgeOne 边缘接口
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

> **资产回收说明：** 部分第三方资产和品牌素材未提交到仓库（`package.json` 通过 `file:vendor/xlsx-0.20.3.tgz` 引用 SheetJS，生产字体、Logo、作者二维码需通过 `node scripts/recover-assets.mjs` 校验回收）。完整静态构建与发布门禁（`node scripts/verify-build.mjs dist`）请参阅 [docs/BUILD.md](docs/BUILD.md)。

---

## 隐私、安全和部署

- 文件处理默认优先使用浏览器本地能力；上传文件前请阅读对应工具页及 [novip.site/security](https://novip.site/security)。
- 本仓库是**不含历史提交的源码快照**：线上生产站点的部署配置、CI 部署凭据与开发历史保留在私有开发仓中。部署到自有托管环境请参见 [docs/BUILD.md](docs/BUILD.md) 与 [backend/README.md](backend/README.md)。
- 安全边界与漏洞反馈请查看 [SECURITY.md](SECURITY.md)。

## 技术合作致谢

感谢生态合作伙伴 **[硅基流动（SiliconFlow）](https://siliconflow.cn/)** 为 **NOVIP AI 学习助手**（[https://novip.site/ai-assistant](https://novip.site/ai-assistant)）提供免费大模型推理资源支持（覆盖 `Qwen/Qwen3-8B`、`deepseek-ai/DeepSeek-R1-0528-Qwen3-8B` 与 `tencent/Hunyuan-MT-7B`），让大学生无需注册、无需自配 API Key 即可直接使用 AI 学习辅导、课堂笔记整理、知识点讲解与中英文献翻译。接入与使用说明见 [硅基流动接入教程](https://novip.site/guides/siliconflow-ai-study-assistant)。

## License

本项目应用代码采用 [MIT License](LICENSE) 开源。`public/fonts/` 下的字体二进制文件按 **SIL OFL 1.1** 等各自协议单独许可，第三方组件许可清单见 [public/third-party-notices.txt](public/third-party-notices.txt) 与 [public/fonts/NOTICE.txt](public/fonts/NOTICE.txt)。

---

如果 NOVIP 对你有帮助，欢迎给公开源码仓库一个 **Star**，或通过 [CONTRIBUTING.md](CONTRIBUTING.md) 提交改进与需求建议。

## 引用 / Citation

- 软件存档（Software archive）: Gong, Ruikai (2026). *NOVIP: Free Browser-Local Tools for University Students (Open-Source Snapshot)*. Zenodo. https://doi.org/10.5281/zenodo.25662981
- 工具数据集（Tool dataset）: Gong, Ruikai (2026). *Browser-Local Free Tools for University Students: A Structured Dataset of 106 Campus Web Tools (December 2026)*. Zenodo. https://doi.org/10.5281/zenodo.25662596
- ORCID: https://orcid.org/0009-0000-3326-940X
