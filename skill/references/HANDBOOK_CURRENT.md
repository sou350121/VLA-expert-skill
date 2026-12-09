# VLA Handbook 當前來源

> 同步日期：2026-12-09（Asia/Shanghai）；來源 commit：`4a31b8089cb355c34cbdb73fc9219842ec89e18e`。
> 此日期只代表已發布檔案的同步，不代表所有研究結論或產業來源已在當日重核。
> 上游文章仍須核對一手來源；自報、歷史補錄及採集缺口維持上游原標記。

涵蓋 902 份理論 Markdown，其中 732 份檔名為論文拆解；兩者不等同獨立論文數。

完整論文／產業／報告／部署入口見 [來源索引](HANDBOOK_INDEX.md)，按需搜尋與讀取。
舊 [專家記憶](VLA_EXPERT_MEMORY.md) 是歷史快照，信念百分比與相變狀態未由本次同步重校準。

## DeepSeek 閱讀導覽

引用為上游節選；閱讀建議為模型建議，並非原論文結論。

### REKI：把记忆注册进 VLA（REKI: Registering Knowledge in VLAs）

來源：[theory/frontier/reki_registering_knowledge_in_vlas_dissection.md](https://github.com/sou350121/VLA-Handbook/blob/4a31b8089cb355c34cbdb73fc9219842ec89e18e/theory/frontier/reki_registering_knowledge_in_vlas_dissection.md)

> REKI 要解决的是：VLA 只看当前帧，遇到两个看起来都像“该往对方走”的位姿时，会在 A、B 之间来回摆。它把每帧 VLM 上下文压成 32 个 register token，只把 K/V 留在 action expert 的 self-attention cache 里，让策略用极低开销看到最近约 2 秒。

閱讀建議（推斷）：閱讀時可先釐清作者主張的記憶機制，再區分基準結果與真實部署限制；把效率描述視為待檢驗的工程宣稱，而非已普遍驗證的結論。

### N₀-VTLA：把触觉变成“未来接触”的 latent 条件

來源：[theory/tactile/n0_vtla_latent_tactile_tokens_2026.md](https://github.com/sou350121/VLA-Handbook/blob/4a31b8089cb355c34cbdb73fc9219842ec89e18e/theory/tactile/n0_vtla_latent_tactile_tokens_2026.md)

> 这篇论文的核心不是给 VLA 加一路“触觉相机”，而是把触觉从观测上下文移到动作专家的预测条件上：冻结 DINOv2 编码基线差分触觉图，轻量 predictor 估计未来 50 步的接触变化 latent z，z 不进入视觉语言 prefix，只条件 action expert。

閱讀建議（推斷）：閱讀時宜把重點放在觸覺表徵被放在哪個條件通路，並留意論文與程式說明可能存在的版本差異；遇到未完整揭露的實驗設定，應保留判斷。

### VLA-Touch：用双层触觉反馈增强 VLA / Enhancing Vision-Language-Action Models with Dual-Level Tactile Feedback

來源：[theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md](https://github.com/sou350121/VLA-Handbook/blob/4a31b8089cb355c34cbdb73fc9219842ec89e18e/theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md)

> VLA-Touch 不是把触觉 token 塞进 VLA 继续预训练，而是把触觉拆成两个接口：高层用 Octopi 把 GelSight 序列读成语言，交给 GPT-4o 重规划；低层用 BRIDGeR 以 RDT-1B 动作为起点做触觉条件精炼。

閱讀建議（推斷）：閱讀時可先辨別高層重規劃與低層動作精煉各自負責什麼，再評估模組化設計的取捨；把作者自述的出版與實驗狀態視為需要另行查核的背景。

### VLA 双周前沿报告 | 2026-11-19 至 2026-12-02

來源：[reports/biweekly/2026-12-02.md](https://github.com/sou350121/VLA-Handbook/blob/4a31b8089cb355c34cbdb73fc9219842ec89e18e/reports/biweekly/2026-12-02.md)

> 这十四天里，采集管线的覆盖并不完整：14 个日历日中只有 11-27 到 12-02 这 6 天有验证完整的回执，11-19 到 11-26 共 8 天缺失或未经验证。所以本期的一切描述，都只针对已采集到的样本，不代表这段时间领域内发生了什么、也没发生什么——没采到的日子，事件对我们完全是未知，不能读成"没事发生"。

閱讀建議（推斷）：閱讀時應先注意樣本覆蓋缺口，再把報告內容理解為已採集樣本中的線索；不要把缺失期間解讀成沒有動態，也不宜把個別條目外推成整體趨勢。
