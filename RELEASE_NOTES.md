## 鱼说 双端同步发布（构建号 `2026123012`）

本次发布同步更新 Windows 版与 macOS 版（Mac 短版本 `3.3.0`），并统一了案件库格式、文书识别交互、多选会话分析与统计口径。

### 下载文件与 SHA-256

| 平台 | 文件 | 大小 | SHA-256 |
| --- | --- | ---: | --- |
| Windows | `yushuo-win.zip` | 20,411,360 字节 | `02147f0d8422e7fc392e8a6ad2cf361b26710e1fa4b541b3cdace0775a9af19d` |
| macOS (Apple Silicon) | `yushuo-mac.zip` | 47,087,323 字节 | `358fe9ddc903586b482483f94e2749f33eae0a35f92eee3efb24c2c0303aceb3` |

### 主要更新

- **案件中心（双端互通）**：案件链、重要日期与 `.ics`、收款冲抵、诉讼费核对、LPR 15 节点分段计息、卷内目录与离线 `pdf-lib 1.17.1` 合并 PDF；两端通过 `cases_store.json` 交换数据。
- **文书识别与归档**：自动跟随当前总领 AI，取消多余通道卡与手动「材料页数」输入框；纯 JS 读取 `.txt/.md/.csv/.json/.docx/.doc` 与电子版 PDF；离线 `pdf.js 4.10.38` 渲染扫描 PDF（默认前 3 页，可选 1–10 页）；API Key 仅存页面内存。
- **全 AI 账户兼容**：兼容 Antigravity、Codex、DeepSeek / DeepSeek Harness、豆包（火山方舟 Ark）、智谱 GLM-4V、通义千问 VL、OpenAI、Ollama 与自定义 OpenAI 兼容接口。
- **待办、多选总结与年报**：日历保留已完成项并配彩带/可静音提示音；多选会话每会话最多 50,000 条、字数不限（预览框超 60,000 字仅省略中段，发送/复制/导出保留全文）；热力图按本地日历年过滤并同日累加。
- **Windows 体验修复**：合并为单一 `启动鱼说.cmd` 自动挂载局部桥接与视觉代理；启动预缓冲首页模板与 `shared.css`/`chat.css`，切页并行等待样式就绪后再切换 DOM。
- **Mac 原生适配**：`main.m` 补齐保存回执、受限 PDF 导出与 A4 打印，保留 `connect-src 'none'` CSP 与旧 2.7 二进制兼容降级，并保留全部 20 个符号链接与 243 个可执行位。

### 验证范围

- **Windows**：Node 40/40、Python 22/22、Chrome 无头回归通过，143 个二进制未改动，首页 `prebufferPage` 生效。
- **macOS（Windows 端验证）**：Node 15/15、Python 5/5、Chrome 无头回归 21/21；ZIP 4,189 个条目 CRC 全过，20 个符号链接、243 个可执行权限位与 3,692 个受保护文件校验一致。

### 使用提醒

- **Windows**：完整解压后直接双击 `启动鱼说.cmd`。
- **macOS**：包内 `鱼说.app` 预编译二进制仍来自 2.7。完整启用新版原生能力，请在 Apple Silicon Mac 上安装 Xcode 命令行工具，进入 `Yushuo-Source` 执行 `./build.command` 重新编译与签名，并实机验收保存、打印、PDF 导出、微信读取与各 AI 账户调用。
