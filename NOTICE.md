# NOTICE — 第三方组件与许可声明

本文件列出「既有结构加固改造设计项目全流程推进工作台」V1.0.0 内嵌的全部第三方组件及其许可，供再分发与合规核查使用。

## 一、本软件

- 名称：既有结构加固改造设计项目全流程推进工作台
- 版本：V1.0.0
- 著作权人：江苏省城市规划设计研究院有限公司（开发者：宋滔）
- 许可：MIT License（全文见 `LICENSE`）

## 二、内嵌第三方组件

以下组件**以源码／文本形式内嵌**于 `src/既有结构加固改造设计项目全流程推进工作台V1.0.html` 内，运行时不从网络加载，发布包中不单独提供组件文件。

| 组件 | 版本 | 用途 | 许可 | 来源 |
|---|---|---|---|---|
| PDF.js（pdfjsLib + pdf.worker） | 2.16.105 | 解析 PDF 文本层、渲染扫描件页面为图像 | Apache License 2.0 | https://github.com/mozilla/pdf.js |
| tesseract.js-core（WASM，LSTM 引擎） | 5.1.1 | 扫描件与图片的中文 OCR 识别 | Apache License 2.0 | https://github.com/naptha/tesseract.js-core |
| chi_sim 中文识别数据 | 4.0.0_best_int | 简体中文语言模型（随 tesseract 引擎加载） | Apache License 2.0 | https://github.com/tesseract-ocr/tessdata_best |

Apache License 2.0 全文见 [`docs/licenses/Apache-2.0.txt`](docs/licenses/Apache-2.0.txt)，
亦可从 https://www.apache.org/licenses/LICENSE-2.0 获取。

## 三、合规义务

1. 再分发本软件（无论是否修改）时，必须同时保留本 `NOTICE.md`、`LICENSE` 与 `docs/licenses/Apache-2.0.txt`，不得删除或修改其中的版权与许可声明。
2. 不得单独抽取、剥离内嵌的 PDF.js、tesseract.js-core 或语言数据另行分发；如需单独使用，请直接采用上述上游项目的原始发行版，并遵守其许可。
3. 修改内嵌组件源码时，须在修改处标注修改说明与日期，并保留原始版权声明。
4. 本软件的 MIT 许可不改变上述组件各自的许可；组件许可与本软件许可冲突时，以组件许可为准。

## 四、自研部分

以下部分为自主实现，未使用第三方运行库：

- 十张填报表的字段定义、完成度统计、改造策略判定与阶段继承逻辑；
- 标准库与历史标准库（按建成年代匹配）数据结构；
- 设计任务书、检测鉴定任务书、技术交底记录的文本与 DOCX 生成（DOCX 为按 OOXML 规范自行拼装 ZIP 与 XML）；
- 资料归档 XLSX 生成（同上，单工作表内联字符串）；
- PKPM 鉴定加固总体参数归一化、参数自检与写回包生成；
- 界面样式与交互（原生 HTML／CSS／JavaScript，无 UI 框架、无图标字体）。

## 五、规范文本说明

软件内引用的国家标准、行业标准、地方标准，仅使用其**编号、名称与条文要点**作为字段名称、提示语与判定依据，不包含标准正文。标准的著作权归发布机构所有，正式使用请以现行有效版本的正式出版物为准。

## 六、字体与图标

界面使用操作系统本地字体（Microsoft YaHei、PingFang SC、Source Han Sans SC 等），不内嵌字体文件；图标为内联 SVG 或字符，不使用第三方图标库。

---

如对本声明有疑问，请联系：10173097@qq.com（开发者：宋滔）。
