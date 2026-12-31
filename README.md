# 鱼说（Windows / macOS）

面向法律实务与日常高频沟通场景的桌面工作台，支持 Windows 与 macOS（Apple Silicon）双端，当前版本为 **v3.4**（构建号 `2026123102`，Mac 短版本 `3.4.0`）。

本仓库发布可下载的双端压缩包与版本更新记录，不含任何个人聊天记录、案件库数据或 API 密钥。

## 下载与校验

请在右侧 **Releases** 页面下载最新压缩包，并用 `SHA256SUMS.txt` 核对完整性：

| 平台 | 文件 | 大小 | 构建号 | SHA-256 |
| --- | --- | ---: | --- | --- |
| Windows | `yushuo-win.zip` | 20,419,292 字节 | `v3.4` / `2026123102` | `447abca3a42c4d7ea11f0e5d8acd4435ef89ff39fc31569056451c075e018b02` |
| macOS (Apple Silicon) | `yushuo-mac.zip` | 47,965,250 字节 | `3.4.0` / `2026123102` | `a8fc6af6571ba37fff73b480f55524e5eb1736c82d538ea93abda6e9a62241b5` |

## 主要功能

- **只读微信记录查看与导出**：读取本机微信记录，支持会话浏览、检索、收藏/朋友圈与导出，不做发送消息或自动回复等写操作。
- **监听对象与总结**：独立的「监听对象」页，左侧管理会话与提醒阈值，右侧按对象分组展示总结（默认按最新更新时间倒序排列，支持折叠、拖拽排序、恢复按时间排及一键清空该对象总结）；针对免打扰/静默群，按已读时间戳与我方最新回复时间之后的真实非系统来信计数。
- **待办与日程**：独立的「日历视图」页包含年/月/周/日/日程/多日/多周七种视图，右侧配有可收起的紧凑日程列（支持近期/当日/全部切换、保留已完成项、完成彩带与可静音提示音）。「待办清单」与「已完成」全宽展示。
- **案件中心（双端 `cases_store.json` 互通）**：覆盖案件链（19 种诉讼阶段、7 种案件类型）、重要日期（`.ics` 导出与单向同步日程）、收款跟踪（按案先到期冲抵）、诉讼费核对（财产案件分档估算与减半提示）、LPR 分段计息（内置 15 个历史节点，支持部分还款与导入利率 JSON），以及卷内目录、A4 封面/目录打印和离线合并 PDF。
- **文书识别与归档**：跟随当前总领 AI，纯 JS 本地提取 TXT、MD、CSV、JSON、DOCX、Word 97–2003 `.doc`（OLE2）与电子版 PDF 正文；离线渲染扫描件 PDF 前 1 至 10 页（默认前 3 页，最长边 1600 像素 JPEG），不调用本地系统 OCR。归档前须人工核对确认，API Key 仅存页面内存。
- **多选会话分析与年报统计**：支持多选会话并按时段分析（每会话最多读取 50,000 条，字数不限；超过 60,000 字仅省略预览中段，发送、复制与导出保留全文）；统计与年报按本地日历年过滤并先合并同日消息，区分「我的活跃天数」「全站最长连续」与「与 TA 连聊/互动」。
- **全 AI 账户兼容**：支持 Antigravity、Codex、DeepSeek / DeepSeek Harness、豆包（火山方舟 Ark）、智谱 GLM-4V、通义千问 VL、OpenAI、Ollama 及自定义 OpenAI 兼容接口。

## 出处、参考资料与开源致谢

### 上游项目与只读钩子

- **[StoriesInWX / SIWX](https://github.com/245678000000/stories-in-wx)**（Windows 底层基线 `v5.13.1`，应用内免责声明亦引用 [ImUpXuu/SIWX](https://github.com/ImUpXuu/SIWX)）：提供 Windows 端后端、只读微信数据读取/解密/导出框架与原始 UI 壳。
- **[wang2032/wechat-macos-reverse](https://github.com/wang2032/wechat-macos-reverse)**（MIT 许可，上游提交 `2dd6f894692248c8c24e2af419b9a84d2a5e2a85`，Copyright (c) 2026 Joey (wang2032)）：macOS 端裁剪集成了该项目的只读链路，包含 `wxhook.dylib`（取密钥钩子）、`wxq`（只读 SQLCipher 查询）、`wxdec`（整库解密）、`wxr.config/wx/core` 与离线导出建库；未包含发送 agent、sendapi、MCP、OpenClaw 集成、自动回复或朋友圈写入等写操作。本地修改见包内 `Yushuo-Source/wechat/README.md`（惰性加载 `libzstd`、改用标准库校验解密结果、去掉账号目录末尾 `_<hash>` 后缀、仅编译只读组件并新增 `bridge/` 诊断与桥接层）。

### 业务设计参考与法规数据

- **[法穿SI Copilot（Lawyer-ray/FachuanHybridSystem）](https://github.com/Lawyer-ray/FachuanHybridSystem)**：「案件中心」的办案能力设计参考了该项目的思路，包括 19 种诉讼阶段、案件链追溯（一审→二审→再审→执行）、收款跟踪、重要日期提醒、诉讼费核对、LPR 分段计息、归档封面/目录/合并 PDF，以及「不向法院自动提交，仅做辅助准备与人工核对」原则。鱼说以纯前端独立模块（`cases_store.json`）重新实现，不含该项目私有数据。
- **[《诉讼费用交纳办法》](https://xzfg.moj.gov.cn/front/law/detail?LawID=1555)**（国家行政法规库）：诉讼费核对模块依据第 13 至 18 条列示财产案件受理费、保全费（上限 5,000 元）、执行费分档及减半规则（多种减半条件叠加仅减一次并提示复核）。
- **[中国银行 LPR 历史报价](https://www.boc.cn/fimarkets/lilv/fd32/201310/t20131031_2591219.html)**：内置 2019-08-20 至 2025-05-20 共 15 个变动节点（1 年期与 5 年期以上），计算采用含起不含止、分段四舍五入至分，并支持导入后续利率 JSON。

### 随包离线开源库

- **`pdf-lib` `1.17.1`**（MIT 许可，随包附 `pdf-lib-LICENSE.md`）：离线合并 PDF 与页数统计。
- **`pdf.js` (`pdfjs-dist`) `4.10.38`**（Apache-2.0 许可，随包附 `pdfjs-LICENSE.txt`）：浏览器端电子版 PDF 文字提取与扫描件 PDF 渲染为 JPEG。
- **Windows 后端运行依赖**（随包 `dist-info/licenses/`）：Flask 3.1.3、Werkzeug 3.1.9、Click 8.5.1、ItsDangerous 2.2.0、MarkupSafe 3.0.4、psutil、pycryptodome、zstandard、pilk、openpyxl 等。可选的本机桥接旧版 `.doc` / PDF 文字层检测依赖用户本机 Python 3.10+、`olefile` 与 `PyMuPDF`。

## 使用方法

### Windows

1. 完整解压 `yushuo-win.zip`，保留同目录的 `siwx-backend` 文件夹。
2. 双击 `启动鱼说.cmd` 打开（仅在当前进程挂载局部 `agy.cmd` 桥接，并在本机装有 Python 3.10+ 时自动管理视觉 CORS 代理 `18801`–`18810`，不修改系统或用户 `PATH`）。
3. 案件数据可通过 `cases_store.json` 导入导出或与 Mac 版互换。

### macOS（Apple Silicon）

本包已同步源码、界面资源和两处 `Info.plist`，保留全部 20 个符号链接与 243 个可执行权限位；包内 `鱼说.app` 预编译二进制仍来自 2.7，改动资源后原签名可能失效。完整启用新版保存回执、原生 PDF 导出与 A4 打印，请在 Apple Silicon Mac 上：

1. 备份原有数据后解压 `yushuo-mac.zip`。
2. 确认已安装 Xcode 命令行工具，进入 `Yushuo-Source` 执行：
   ```bash
   ./build.command
   ```
3. 使用前核对实机权限、文件保存/取消、打印/PDF 导出、真实微信读取与各 AI 账户调用。

## 更新日志与已知边界

详细改动记录见 [CHANGELOG.md](./CHANGELOG.md)。

- API Key 均仅存当前页面内存，离开页面、刷新、收起面板或改动服务地址时清空。
- 自动化测试基于合成数据和模拟接口完成；真实账号云端识别效果、Mac 原生编译签名、多屏缩放及提示音观感需实机确认。
- Antigravity 与 DeepSeek Harness 在 Mac 端目前通过兼容端点接入，未做原生 CLI 附件调用。
