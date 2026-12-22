# VLA Handbook 當前來源

> 同步日期：2026-12-22（Asia/Shanghai）；來源 commit：`8de1ea4d8969a6b575921c9b74f46d563153c26e`。
> 此日期只代表已發布檔案的同步，不代表所有研究結論或產業來源已在當日重核。
> 上游文章仍須核對一手來源；自報、歷史補錄及採集缺口維持上游原標記。

涵蓋 953 份理論 Markdown，其中 783 份檔名為論文拆解；兩者不等同獨立論文數。

完整論文／產業／報告／部署入口見 [來源索引](HANDBOOK_INDEX.md)，按需搜尋與讀取。
舊 [專家記憶](VLA_EXPERT_MEMORY.md) 是歷史快照，信念百分比與相變狀態未由本次同步重校準。

## DeepSeek 閱讀導覽

引用為上游節選；閱讀建議為模型建議，並非原論文結論。

### REKI：把记忆注册进 VLA（REKI: Registering Knowledge in VLAs）

來源：[theory/frontier/reki_registering_knowledge_in_vlas_dissection.md](https://github.com/sou350121/VLA-Handbook/blob/8de1ea4d8969a6b575921c9b74f46d563153c26e/theory/frontier/reki_registering_knowledge_in_vlas_dissection.md)

> REKI 要解决的是：VLA 只看当前帧，遇到两个看起来都像“该往对方走”的位姿时，会在 A、B 之间来回摆。它把每帧 VLM 上下文压成 32 个 register token，只把 K/V 留在 action expert 的 self-attention cache 里，让策略用极低开销看到最近约 2 秒。

閱讀建議（推斷）：可先掌握它如何把短期上下文留在动作专家的缓存中，再回看评测与限制。

### N₀-VTLA：把触觉变成“未来接触”的 latent 条件

來源：[theory/tactile/n0_vtla_latent_tactile_tokens_2026.md](https://github.com/sou350121/VLA-Handbook/blob/8de1ea4d8969a6b575921c9b74f46d563153c26e/theory/tactile/n0_vtla_latent_tactile_tokens_2026.md)

> 这篇论文的核心不是给 VLA 加一路“触觉相机”，而是把触觉从观测上下文移到动作专家的预测条件上：冻结 DINOv2 编码基线差分触觉图，轻量 predictor 估计未来 50 步的接触变化 latent z，z 不进入视觉语言 prefix，只条件 action expert。

閱讀建議（推斷）：建議先區分觸覺是作為觀測上下文，還是作為動作專家的條件，再閱讀訓練流程與限制。

### VLA-Touch：用双层触觉反馈增强 VLA / Enhancing Vision-Language-Action Models with Dual-Level Tactile Feedback

來源：[theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md](https://github.com/sou350121/VLA-Handbook/blob/8de1ea4d8969a6b575921c9b74f46d563153c26e/theory/tactile/vla_touch_dual_level_tactile_feedback_2025.md)

> VLA-Touch 不是把触觉 token 塞进 VLA 继续预训练，而是把触觉拆成两个接口：高层用 Octopi 把 GelSight 序列读成语言，交给 GPT-4o 重规划；低层用 BRIDGeR 以 RDT-1B 动作为起点做触觉条件精炼。

閱讀建議（推斷）：可先留意高層與低層介面各自處理什麼，再對照作者如何描述模組化取捨與評測限制。

### VLA 双周前沿报告 | 2026-12-03 至 2026-12-16

來源：[reports/biweekly/2026-12-16.md](https://github.com/sou350121/VLA-Handbook/blob/8de1ea4d8969a6b575921c9b74f46d563153c26e/reports/biweekly/2026-12-16.md)

> 本期留存样本覆盖 12-03 到 12-16，实际可核验的完整日只有 12 天（12-04 到 12-10、12-12 到 12-16）；12-03 仅确认采集状态，12-11 仅做过期刊复核，12-11 缺完整回执。

閱讀建議（推斷）：閱讀時宜先確認資料覆蓋與缺漏，再把本期描述視為已採集樣本，而非全領域趨勢。

### 🏭 行业判断地图

來源：[companies/industry_mainline.md](https://github.com/sou350121/VLA-Handbook/blob/8de1ea4d8969a6b575921c9b74f46d563153c26e/companies/industry_mainline.md)

> 本周不存在可核验的新增融资或估值事实，管道与订单储备不能被视为资金到账或估值抬升；考虑到 Physical Intelligence 多日缺失，融资状态仍待核。

閱讀建議（推斷）：閱讀時可把來源陳述與待核判斷分開，避免把計畫、管道或訂單儲備當成已實現結果。
