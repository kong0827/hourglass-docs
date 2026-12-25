# 第三方组件与许可清单（THIRD-PARTY-NOTICES）

沙漏 Hourglass 本体在 [PolyForm Noncommercial License 1.0.0](LICENSE) 下分发（**非商业使用**；商业使用需向版权持有人另行取得授权）。本文件列出随产品一同使用的第三方组件及其许可证。

第三方组件的版权归各自权利人所有，沿用其原始许可证，不因本产品的许可证而改变；本产品的非商业限制**不**适用于这些第三方组件。表中未标注具体版本的组件，版本以上游发布与仓库构建时的实际依赖为准。

## 一、前端内嵌库（`frontend/vendor/`）

前端为零构建方案，以下库以压缩产物形式随前端分发。

| 组件 | 版本 | 许可证 | 位置 |
| --- | --- | --- | --- |
| marked | 12.0.2 | MIT（Copyright (c) 2011-2024, Christopher Jeffrey） | `vendor/markdown/marked.min.js` |
| DOMPurify | 3.4.17 | Apache-2.0 **或** MPL-2.0 双许可（(c) Cure53 and other contributors） | `vendor/markdown/purify.min.js` |
| turndown | 7.2.0 | MIT（Copyright (c) 2017 Dom Christie） | `vendor/markdown/turndown.js` |
| turndown-plugin-gfm | 1.0.2 | MIT（Copyright (c) 2017 Dom Christie） | `vendor/markdown/turndown-plugin-gfm.js` |
| SheetJS（xlsx.js，社区版） | 1.15.0 | Apache-2.0（社区版） | `vendor/sheetjs/xlsx.full.min.js` |
| SunEditor | 见上游发布 | MIT | `vendor/suneditor/suneditor.min.{js,css}` |
| SunEditor 中文语言包 | 2.47.0 | MIT（Copyright 2019 JiHong Lee） | `vendor/suneditor/lang/zh_cn.js` |
| Univer（`@univerjs/*` 开源包） | 见上游发布 | Apache-2.0 | `vendor/univer/*.js` |
| React / ReactDOM | 18.3.1 | MIT（Copyright (c) Meta Platforms, Inc. and affiliates） | `vendor/univer/react.min.js`、`react-dom.min.js` |
| RxJS | 见上游发布 | Apache-2.0 | `vendor/univer/rxjs.umd.min.js` |
| redi（`@wendellhu/redi`） | 见上游发布 | 以上游仓库声明为准 | `vendor/univer/redi.js`、`redi-react.js` |

Univer 相关说明：

1. Univer 上游同时存在开源包（Apache-2.0）与商业 Pro 包（独立商业授权）。本项目仅包含开源包，**未包含** `@univerjs-pro/*` 商业授权包。
2. `vendor/univer/telemetry.js` 会被 `frontend/js/core/sheet-viewer.js` 加载；使用或再分发前，请确认遥测配置符合你的部署与告知要求。

## 二、后端依赖（`backend/pom.xml`）

后端以 Spring Boot 可执行 jar 运行，jar 内含以下传递依赖。

| 组件 | 许可证 | 备注 |
| --- | --- | --- |
| Spring Boot / Spring Framework / Spring Security | Apache-2.0 | |
| MyBatis、mybatis-spring-boot-starter | Apache-2.0 | |
| Apache POI（poi、poi-ooxml、poi-ooxml-full、poi-scratchpad） | Apache-2.0 | Word 导入与在线表格依赖 |
| Apache HttpClient、commons-codec | Apache-2.0 | |
| jsoup 1.23.2 | MIT | 富文本白名单清洗 |
| fr.opensagres.poi.xwpf.converter.xhtml 2.0.4 | 以上游仓库声明为准 | docx → XHTML 转换 |
| openhtmltopdf-pdfbox 1.0.10 | LGPL-2.1（jar 内同时附 LGPL-3 文本） | 服务端 PDF 导出 |
| Apache PDFBox 2.0.24 | Apache-2.0 | PDF 生成（openhtmltopdf 传递依赖） |
| Noto Sans SC（Regular） | SIL Open Font License 1.1 | 随包字体 `backend/src/main/resources/fonts/NotoSansSC-Regular.ttf`，许可全文见同目录 `NotoSansSC-OFL.txt` |
| Lombok | MIT | 编译期，不打入产物 |
| **MySQL Connector/J** | **GPL-2.0 + Oracle FOSS/Universal FOSS Exception** | 见下 |

### openhtmltopdf 的 LGPL 说明

服务端 PDF 使用 `openhtmltopdf-pdfbox`（LGPL-2.1）。如再分发包含该库的构建产物，请随附 LGPL 许可文本，并说明用户可以替换该组件（例如替换 `hourglass-server.jar` 中对应类，或改用独立 classpath 版本）。自托管使用自身构建、不再分发时不涉及额外动作。

### MySQL Connector/J 的许可说明

MySQL Connector/J 采用 **GPLv2 + Oracle FOSS Exception**。该例外通常以组合分发的应用采用 Oracle 认可的**开源许可证**为前提；本项目采用 PolyForm Noncommercial License 1.0.0，属于「源码可用（source-available）」而非 OSI 认可的开源许可证，因此 FOSS Exception 可能不适用于包含该驱动的构建产物再分发。`backend/pom.xml` 中 `mysql-connector-j` 为 `runtime` 作用域，会被 Spring Boot 打进 `hourglass-server.jar`。

本项目不对外提供源码或构建产物下载。如你计划再分发构建产物，请自行确认并满足相关许可要求，例如不随包分发驱动（改为部署者自行提供，通过 `-Dloader.path=...` 加载）、改用兼容许可的驱动，或另行取得授权。

## 三、清单维护

前端库以压缩产物入库，无包管理器清单，按 `vendor/` 目录逐个记录上游仓库与版本；后端传递依赖以 `backend/pom.xml` 与实际构建产物为准，升级依赖时同步更新本文件。完整传递依赖清单可用 `license-maven-plugin` 生成参考：

```bash
mvn -f backend/pom.xml org.codehaus.mojo:license-maven-plugin:add-third-party \
    -Dlicense.outputDirectory=. -Dlicense.thirdPartyFilename=backend-third-party.txt
```
