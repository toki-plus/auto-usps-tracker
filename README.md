# Auto USPS Tracker · 批量查询 USPS 物流并导出 Excel

[English](./README_en.md)

Auto USPS Tracker 把一批 USPS 运单号整理成一份物流跟进表。每行贴一个单号，也可以附上自己的订单编号。工具在后台分批查询并导出 Excel，表里能查看最新状态、状态详情和物流历史，查不到结果的运单也会单独标记。

[看界面和报表](#界面与操作演示) · [看完整流程](#从导入到导出报表) · [查看公开状态](#公开状态) · [联系作者](#联系作者)

## 项目背景

跨境电商和客服经常要对照内部订单与物流单号。逐个打开 USPS 查询页，很难在同一张表里追踪没查到的包裹、运输中的包裹和需要人工介入的异常件。这个工具把输入校验、查询和导出串在一个桌面窗口里，方便拿到结果后按状态筛选。

## 适用人群

- 需要定期汇总 USPS 订单状态的跨境电商运营。
- 负责跟进运输异常或回复客户查询的客服。
- 正在设计批量跟踪和 Excel 输出的开发者。

## 实际使用示例

例如准备一批今天要回查的运单，把内部订单编号和物流单号放在同一行。查询结束后打开 Excel，先筛出物流异常和未获查询结果的记录，再看状态详情和历史轨迹。后续跟进时，直接用表里的内部编号找到对应订单。

## 界面与操作演示

<p align="center">
  <img src="./images/cover_software01.png" alt="软件主界面" width="800"/>
  <br>
  <em>软件主界面：导入单号、配置参数并跟踪查询进度。</em>
</p>
<p align="center">
  <img src="./images/cover_software02.png" alt="导出表格展示" width="800"/>
  <br>
  <em>导出的 Excel 报告：状态分组、格式统一，可直接用于跟进。</em>
</p>

## 从导入到导出报表

### 粘贴单号并检查输入

输入区每行接收一个单号。要在报表保留内部编号，可以在单号前加一个自定义 ID，中间以空格分隔。例如：

```text
内部编号 USPS单号
```

上面是一行的格式示意。该版本只接收超过 15 位的纯数字单号，无效单号会跳过，重复单号保留首次出现时对应的 ID。一行写了两个以上字段会中止本次提交，可改正后重新查询。

### 查进度和异常

点击「开始查询」后，后台依次处理每批 35 个单号，界面显示日志和进度。某批查询出错或没有结果时最多尝试三次。依然取不到的结果会被标记，便于区分 USPS 返回的物流状态与查询暂未拿到结果。查询依赖 USPS 网页可访问且页面结构可以解析。

### 打开 Excel 并跟进

正常完成且有结果时，程序在 `output` 下保存 `usps_tracking_results_<时间戳>.xlsx`。可用界面按钮打开表格目录。表内包含以下内容：

| 字段 | 用途 |
| --- | --- |
| 运单号 | 用来核对 USPS 对应包裹。 |
| 自定义 ID | 与内部订单或工单对应，使用了 ID 的输入才有。 |
| 最新状态和详细状态 | 快速确认当前进度和异常描述。 |
| 物流历史 | 回溯包裹的状态变化，供人工核对。 |

手动停止或遇到致命错误时，不会进入正常导出流程。检查并跟进异常时，应以实际生成的报表及 USPS 原始记录为准。

## 公开状态

本仓库展示项目资料和脱敏截图，说明已对照历史源码副本中的 1.2.0 版本。公开示例适合了解界面和输出格式。实际使用查询工具时，请仅处理有权查询的记录，并对用于客户沟通的结果进行复核。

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

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎通过[我的 GitHub 主页](https://github.com/toki-plus)联系我。

## 许可证

详见仓库中的 [LICENSE](./LICENSE)。
