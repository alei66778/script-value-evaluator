# 短剧剧本价值评估 · Script Value Evaluator

把短剧剧本（或大纲+前3集）丢给 AI，按蒸馏自开源编剧 Skills 的方法 + 抖音/红果受众画像数据，综合判断这套剧本的价值：

- **100 分评分 + 评级**（S / A / B+ / B / C），选题分与剧本分分开
- **目标受众判定**：主受众、次受众、与红果/抖音画像匹配度
- **变现路径判定**：红果 IAA 分账 / 付费解锁 / 品牌定制 / 漫剧量产 / 剧本保底分成
- **价值估算区间**：扑街/合格/爆款三档情景 + 成本量级 + 回本播放量（估算，非承诺）
- **红线扫描**：剧名严控词、未成年霸凌美化等一票否决项
- **前三项改进建议**：按提分性价比排序

## 快速开始

这是一个 Agent Skill（兼容 Muse 等支持 Skills 的工具）：

```bash
git clone https://github.com/alei66778/script-value-evaluator.git \
  ~/workspace/custom-skills/script_value_evaluator
```

然后对 AI 说：

> 评估剧本：[粘贴剧本或大纲]，目标平台红果，40集，每集45秒，AI真人制作。

## 方法来源

- 开源编剧 Skills 方法蒸馏（只学方法，不复制代码）：shuohao-skills（Apache-2.0）、drama-skills（MIT）、manju-laoli-skill（MIT）、short-drama-factory（MIT）、screenwriter-skill（MIT）、awesome-short-drama-skills（CC0）
- 受众与题材数据：QuestMobile 2026-02 短剧APP行业数据、DataEye 2025 题材数据（公开报道口径，详见 research.md 来源章）
- 变现金额：平台公告与公开报道转述，各来源口径冲突处已标注

## 评分体系（100分8维度）

| 维度 | 权重 |
|---|---|
| 选题与赛道 | 15 |
| 第一集生死线 | 15 |
| 爽点密度与兑现 | 15 |
| 人设与台词 | 12 |
| 结构与长线 | 12 |
| 受众匹配 | 11 |
| 制作可行性 | 8 |
| 合规与红线 | 12 |

一票否决：未成年人霸凌美化、违法犯罪美化、低俗色情擦边主线——总分封顶40，标注不可投。

## 免责声明

价值估算为区间+假设，不是收益承诺；实际以平台结算为准。爆款率约0.5%量级（公开报道口径）。本项目不保证过审、不代投稿。

## License

MIT
