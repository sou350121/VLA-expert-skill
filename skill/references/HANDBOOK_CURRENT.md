# VLA Handbook 當前來源

> 同步日期：2027-01-01（Asia/Shanghai）；來源 commit：`47557818ceac7340c535f45ae806767905bc7870`。
> 此日期只代表已發布檔案的同步，不代表所有研究結論或產業來源已在當日重核。
> 上游文章仍須核對一手來源；自報、歷史補錄及採集缺口維持上游原標記。

涵蓋 991 份理論 Markdown，其中 821 份檔名為論文拆解；兩者不等同獨立論文數。

完整論文／產業／報告／部署入口見 [來源索引](HANDBOOK_INDEX.md)，按需搜尋與讀取。
舊 [專家記憶](VLA_EXPERT_MEMORY.md) 是歷史快照，信念百分比與相變狀態未由本次同步重校準。

## DeepSeek 閱讀導覽

引用為上游節選；閱讀建議為模型建議，並非原論文結論。

### REKI：把记忆注册进 VLA（REKI: Registering Knowledge in VLAs）

來源：[theory/frontier/reki_registering_knowledge_in_vlas_dissection.md](https://github.com/sou350121/VLA-Handbook/blob/47557818ceac7340c535f45ae806767905bc7870/theory/frontier/reki_registering_knowledge_in_vlas_dissection.md)

> REKI 要解决的是：VLA 只看当前帧，遇到两个看起来都像“该往对方走”的位姿时，会在 A、B 之间来回摆。它把每帧 VLM 上下文压成 32 个 register token，只把 K/V 留在 action expert 的 self-attention cache 里，让策略用极低开销看到最近约 2 秒。

閱讀建議（推斷）：可先抓住「短時記憶嵌入動作專家」這條主線，再回看架構與實驗；文中效率與基準主張宜視為作者報告。

### N₀-VTLA：把触觉变成“未来接触”的 latent 条件

來源：[theory/tactile/n0_vtla_latent_tactile_tokens_2026.md](https://github.com/sou350121/VLA-Handbook/blob/47557818ceac7340c535f45ae806767905bc7870/theory/tactile/n0_vtla_latent_tactile_tokens_2026.md)

> 这篇论文的核心不是给 VLA 加一路“触觉相机”，而是把触觉从观测上下文移到动作专家的预测条件上：冻结 DINOv2 编码基线差分触觉图，轻量 predictor 估计未来 50 步的接触变化 latent z，z 不进入视觉语言 prefix，只条件 action expert。

閱讀建議（推斷）：建議先區分觸覺被放在觀測上下文或動作條件的位置，再讀訓練流程與實驗限制；版本差異與評測細節值得另行核對。

### VLA-Touch：用双层触觉反馈增强 VLA / Enhancing Vision-Language-Action Models with Dual-Level Tactile Feedback

來源：[theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md](https://github.com/sou350121/VLA-Handbook/blob/47557818ceac7340c535f45ae806767905bc7870/theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md)

> VLA-Touch 不是把触觉 token 塞进 VLA 继续预训练，而是把触觉拆成两个接口：高层用 Octopi 把 GelSight 序列读成语言，交给 GPT-4o 重规划；低层用 BRIDGeR 以 RDT-1B 动作为起点做触觉条件精炼。

閱讀建議（推斷）：可把它當成松耦合的觸覺外掛來讀，留意高層重規劃與低層動作精煉的分工，以及模組化帶來的評測邊界。

### VLA 双周前沿报告 | 2026-12-17 至 2026-12-30

來源：[reports/biweekly/2026-12-30.md](https://github.com/sou350121/VLA-Handbook/blob/47557818ceac7340c535f45ae806767905bc7870/reports/biweekly/2026-12-30.md)

> 方法族标注只覆盖 619 篇本地留存样本，其中标注为加速的仅触觉一类（7 日 17 篇、14 日 25 篇）——这是本地标注结果，不是整个领域的方向性判断。

閱讀建議（推斷）：閱讀時宜把本地樣本標註與整體領域趨勢分開，避免把報告內的覆蓋範圍當成普遍結論。

### 🏭 行业判断地图

來源：[companies/industry_mainline.md](https://github.com/sou350121/VLA-Handbook/blob/47557818ceac7340c535f45ae806767905bc7870/companies/industry_mainline.md)

> 来源陈述：据同一公告，Agility 称已获得超过 3 亿美元受合同里程碑约束的 Digit 5 多年订单。

閱讀建議（推斷）：建議把訂單儲備與實際交付、收入分開理解，並留意里程碑條件，不宜把公告措辭直接當成營收訊號。
