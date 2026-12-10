# Auto USPS Tracker

[简体中文](./README.md) · [English](./README_en.md)

把一批 USPS 物流单号粘贴到桌面窗口，查询当前状态和可取得的历史轨迹，然后导出 **一张可以交回运营流程的 Excel**。每行可带内部订单 ID，方便把报告与原始订单对应起来。

> 这是面向跨境电商的脱敏技术案例。完整程序和运行配置未公开。

**导航** · [适用场景](#项目背景与适用人群) · [功能](#功能一览) · [使用流程](#使用流程) · [报告字段](#excel-报告) · [常见问题](#常见问题) · [联系](#联系作者)

## 项目背景与适用人群

物流查询解决的是一个包裹当前在哪里，运营还要回答哪些订单已有更新、哪些缺少记录、哪些需要客服跟进。逐条打开查询页面，再把结果抄回订单表，容易遗漏对账所需的字段。Auto USPS Tracker 把单号校验、分批查询、轨迹整理和报表输出接成一次桌面操作。

| 适用人群 | 适用任务 |
| --- | --- |
| 跨境电商卖家与运营 | 集中复核一批 USPS 发货单，按原订单清单对回结果 |
| 客服与履约团队 | 在一张表查看最新状态和历史轨迹，找出需要再次核实的记录 |
| 仓配或供应链人员 | 对某一时点的物流状态留档，交接未能查到结果的包裹 |

## 项目亮点与定位

- **保留订单对应关系。** 单号可带自定义 ID。导出按有效输入顺序排列，便于和原订单清单对照。
- **最新状态与历史轨迹同表。** 每个单号占一行。报告可以保留最新状态、页面详情，以及由日期时间、状态和地点组成的多行轨迹。
- **未返回的单号可定位。** 在完成的批次里，无结果或访问异常的记录也会留在报告，便于人工复查。
- **一次性批量复核。** 桌面流程从粘贴文本直接走到本地 XLSX，适合定期核对与交接。

| 工作方式 | 适用场景 |
| --- | --- |
| [USPS 官方查询](https://www.usps.com/manage/) | 在承运商页面查看单个或一组包裹的官方跟踪状态 |
| [AfterShip Tracking 的 CSV 导入](https://support.aftership.com/en/tracking/articles/15441408-understanding-aftership-tracking-s-csv-import-feature) | 将单号批量导入持续跟踪的平台流程，并配合通知和后台管理 |
| **Auto USPS Tracker** | 把已有的 USPS 单号清单做一次批量复核，得到带内部 ID、历史轨迹和失败标记的本地 Excel |

## 功能一览

| 模块 | 实际行为 |
| --- | --- |
| 文本输入 | 每行粘贴一个物流单号，也可在单号之前加一个内部 ID，以空白分隔 |
| 校验与去重 | 接受超过 15 位的纯数字单号。无效单号会跳过，重复单号保留首次关联。一行超过两个字段时，会提示该行并终止提交 |
| 后台分批查询 | 一个后台进程按每批 35 个单号依次查询；界面显示批次进度和运行日志 |
| 状态与轨迹解析 | 读取页面可取得的最新状态、状态详情和历史事件。仅创建标签的包裹可返回标签状态与说明 |
| 失败处理 | 空结果或批次异常最多尝试三次。仍未取得结果的单号写入相应失败状态 |
| 任务控制 | 开始查询、手动停止、查看运行日志、打开报告目录 |
| Excel 格式 | 单号与自定义 ID、彩色表头、单元格边框、多行文本换行、自适应列宽 |

## 使用流程

1. **准备单号。** 从订单表复制单号列，也可准备内部订单 ID 加单号。ID 里不使用空格，单号保留原始数字文本。
2. **提交查询。** 粘贴到输入区，点击“开始查询”。工具先校验格式和去重，再启动后台任务。
3. **查看进度。** 在运行日志中查看处理到哪一批以及是否发生异常。需要结束时可点击“停止查询”。
4. **取回并复核。** 任务正常完成且返回结果时，点击“打开表格目录”，查看生成的 XLSX。核对失败记录和状态为空的包裹，再用于交接或客户沟通。

输入的两种格式如下。尖括号内为字段占位符。

```text
<USPS物流单号>
<内部订单ID> <USPS物流单号>
```

## Excel 报告

报告文件名为 `output/usps_tracking_results_<时间戳>.xlsx`。当查询任务正常完成且有结果时自动写入。

| 字段 | 含义 |
| --- | --- |
| 自定义 ID / 单号 | 使用双字段输入时增加此列。纯单号行使用单号代替 ID |
| 物流单号 | 去重并通过格式校验的输入单号 |
| 最新状态 | USPS 页面显示的当前状态，或工具标记的查询异常 |
| 详细状态 | 页面能提供的状态说明 |
| 物流历史 | 可取得的历史事件，每行包含日期时间、事件描述和地点（如有） |

## 技术架构

```text
PyQt5 桌面窗口 → 文本校验与去重
  → 浏览器后台进程 → USPS 分批查询与页面解析
  → 状态与历史记录 → pandas / openpyxl → 本地 Excel
```

## 软件截图

<p align="center">
  <img src="./images/cover_software01.png" alt="USPS 批量单号输入和查询进度" width="800"/>
</p>

<p align="center">
  <img src="./images/cover_software02.png" alt="USPS Excel 报告示例" width="800"/>
</p>

## 常见问题

- **为什么有单号未进入报告？** 无效格式会在预检时被跳过，重复项保留一行。已接受但未查到结果的单号会在正常生成的报告中标记异常。
- **为什么物流历史为空？** USPS 可能仅返回标签已创建的状态，或者没有展示历史事件。页面变更或访问异常也会影响可取得的数据。
- **手动停止后会导出部分结果吗？** 停止会终止后台进程。标准导出在任务正常完成并收到结果时触发。
- **报告会自动更新吗？** 每次点击查询生成一个时间点的快照。持续更新需要重新发起查询。

自动化查询应遵守 USPS 的服务条款和允许的请求方式。提交问题、日志或截图前，请脱敏真实单号、内部订单 ID 和客户信息。

## 📂 更多项目

- [video-mover](https://github.com/toki-plus/video-mover) — 多平台内容分发自动化流水线：素材处理、文案生成、定时调度与多平台适配
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — 长视频智能初筛：Whisper 转写 + LLM 评分 + 人工终审，分钟级定位高光片段
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — 文案到短视频的桌面工作流，关键节点保留人工确认
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — 多模型 AIGC 视频生成流水线：文生图、图生视频、文生音乐的异步编排
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — 素材库结构化与脚本重组的视频再创作工作流
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 受控执行框架：工具约束、风控规则、状态管理与异步桥接
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — 面向 MT5 的 AI 交易助手与 EA 工程化框架
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — 基于高帧率抽帧混合的视频再创作实验工具
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — 网易云音乐下载桌面应用：扫码登录、下载队列、ID3 元数据写入

## 许可证

公开仓库采用 MIT 许可证，具体条款见 [LICENSE](https://github.com/toki-plus/auto-usps-tracker/blob/main/LICENSE)。

## 联系作者

- 邮箱 · [toki.lai@outlook.com](mailto:toki.lai@outlook.com)
- GitHub · [@toki-plus](https://github.com/toki-plus)
- 微信 · 扫码联系，请注明项目名称和来意。

<img src="https://raw.githubusercontent.com/toki-plus/ai-ttv-workflow/main/assets/images/wechat.png" alt="Toki 的微信联系二维码" width="180"/>
