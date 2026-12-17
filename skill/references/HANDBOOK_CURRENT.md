# VLA Handbook 當前來源

> 同步日期：2026-12-17（Asia/Shanghai）；來源 commit：`e212a07cc068922f1ddb9823abd4910a83b42d4f`。
> 此日期只代表已發布檔案的同步，不代表所有研究結論或產業來源已在當日重核。
> 上游文章仍須核對一手來源；自報、歷史補錄及採集缺口維持上游原標記。

涵蓋 930 份理論 Markdown，其中 760 份檔名為論文拆解；兩者不等同獨立論文數。

完整論文／產業／報告／部署入口見 [來源索引](HANDBOOK_INDEX.md)，按需搜尋與讀取。
舊 [專家記憶](VLA_EXPERT_MEMORY.md) 是歷史快照，信念百分比與相變狀態未由本次同步重校準。

## DeepSeek 閱讀導覽

引用為上游節選；閱讀建議為模型建議，並非原論文結論。

### REKI：把记忆注册进 VLA（REKI: Registering Knowledge in VLAs）

來源：[theory/frontier/reki_registering_knowledge_in_vlas_dissection.md](https://github.com/sou350121/VLA-Handbook/blob/e212a07cc068922f1ddb9823abd4910a83b42d4f/theory/frontier/reki_registering_knowledge_in_vlas_dissection.md)

> REKI 要解决的是：VLA 只看当前帧，遇到两个看起来都像“该往对方走”的位姿时，会在 A、B 之间来回摆。它把每帧 VLM 上下文压成 32 个 register token，只把 K/V 留在 action expert 的 self-attention cache 里，让策略用极低开销看到最近约 2 秒。

閱讀建議（推斷）：阅读时可先抓作者如何把短期历史压成可复用状态，再检查它对延迟与稳定性的说明边界。

### N₀-VTLA：把触觉变成“未来接触”的 latent 条件

來源：[theory/tactile/n0_vtla_latent_tactile_tokens_2026.md](https://github.com/sou350121/VLA-Handbook/blob/e212a07cc068922f1ddb9823abd4910a83b42d4f/theory/tactile/n0_vtla_latent_tactile_tokens_2026.md)

> 这篇论文的核心不是给 VLA 加一路“触觉相机”，而是把触觉从观测上下文移到动作专家的预测条件上：冻结 DINOv2 编码基线差分触觉图，轻量 predictor 估计未来 50 步的接触变化 latent z，z 不进入视觉语言 prefix，只条件 action expert。三阶段训练先 grounding z、再教 expert 消费 z、最后端到端联合；ALTER 再把部署数据转成 stage-relative 优势标签做离线改进。

閱讀建議（推斷）：阅读时先分清触觉是作为观测输入还是作为动作条件，并留意离线改进阶段与在线策略的关系。

### VLA-Touch：用双层触觉反馈增强 VLA / Enhancing Vision-Language-Action Models with Dual-Level Tactile Feedback

來源：[theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md](https://github.com/sou350121/VLA-Handbook/blob/e212a07cc068922f1ddb9823abd4910a83b42d4f/theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md)

> VLA-Touch 不是把触觉 token 塞进 VLA 继续预训练，而是把触觉拆成两个接口：高层用 Octopi 把 GelSight 序列读成语言，交给 GPT-4o 重规划；低层用 BRIDGeR 以 RDT-1B 动作为起点做触觉条件精炼。它的工程赌注是模块化、松耦合，在触觉增强阶段固定 base VLA；RDT 此前做过无触觉微调；代价是外部 VLM API、额外控制器训练、8 Hz 控制频率和有限的真机评测。

閱讀建議（推斷）：阅读时可把注意力放在高低层接口如何分工，以及固定基础模型带来的工程取舍，不必先纠结模块命名。

### VLA 双周前沿报告 | 2026-12-03 至 2026-12-16

來源：[reports/biweekly/2026-12-16.md](https://github.com/sou350121/VLA-Handbook/blob/e212a07cc068922f1ddb9823abd4910a83b42d4f/reports/biweekly/2026-12-16.md)

> 本期留存样本覆盖 12-03 到 12-16，实际可核验的完整日只有 12 天（12-04 到 12-10、12-12 到 12-16）；12-03 仅确认采集状态，12-11 仅做过期刊复核，12-11 缺完整回执。旧记录没有完整性证明，但并不是采集全部失败。下文只描述已采集到的样本，不做全领域趋势判断。

閱讀建議（推斷）：阅读这份报告时，先留意样本完整性与日期口径的限制，再把要点当作已采集样本的摘要，而不是全景结论。

### 🏭 行业判断地图

來源：[companies/industry_mainline.md](https://github.com/sou350121/VLA-Handbook/blob/e212a07cc068922f1ddb9823abd4910a83b42d4f/companies/industry_mainline.md)

> 来源陈述：据 Agility Robotics 在 2026-11-18 发布的公告，公司任命 Daniel Diez 为总裁、Christopher Sullivan 为首席产品官、Ana Lang 为首席行政官，并称此次调整旨在支撑上市公司运营并聚焦增长。

閱讀建議（推斷）：阅读时可将人事调整与融资、估值等资本事件分开看待，并留意文中标注的待核问题。
