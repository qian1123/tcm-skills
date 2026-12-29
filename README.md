# tcm-skills

中医相关 Agent Skills 合集（供 DSH / Claude Code / Codex 等 Agent 宿主安装使用）。

## 技能清单

| 技能 | 用途 | 来源 |
| --- | --- | --- |
| [tcm-constitution-analyzer](tcm-constitution-analyzer/) | 中医体质辨识：分析体质数据、识别体质类型、个性化养生建议 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) |
| [zhang-zhongjing-perspective](zhang-zhongjing-perspective/) | 张仲景辨证论治思维框架（医圣 · 经方） | [digoal/skills](https://github.com/digoal/skills) |
| [ni-haixia-perspective](ni-haixia-perspective/) | 倪海厦经方临床思维框架 | [digoal/skills](https://github.com/digoal/skills) |
| [sun-simiao-perspective](sun-simiao-perspective/) | 孙思邈临床思维与养生框架（药王） | [digoal/skills](https://github.com/digoal/skills) |
| [tcm-network-pharmacology](tcm-network-pharmacology/) | 中药网络药理学分析（R / TCMDATA） | [YuLab-SMU/TCMDATA](https://github.com/YuLab-SMU/TCMDATA) |
| [healthfit-cn](healthfit-cn/) | 中西医融合全维度健康管理：训练、营养、数据追踪、体质、舌诊 | [LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills) |
| [collect-tcm-prescriptions](collect-tcm-prescriptions/) | 中药方剂收集、规范化、翻译、去重与合规审查 | [ucoingroup/tcm-skill](https://github.com/ucoingroup/tcm-skill) |

## 安装

每个技能目录含 `SKILL.md`（部分带 `references/`），拷入宿主的技能目录即可：

```bash
# DSH / Claude Code 项目级
cp -r tcm-skills/<skill> .agents/skills/
```

## 收录时间

2026-12-29，由 DSH 从上述上游仓库检索并收录。