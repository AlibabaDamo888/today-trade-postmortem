# today-trade-postmortem

```yaml
skill: trade-postmortem
repo: https://github.com/AlibabaDamo888/today-trade-postmortem
for: Today (todayai.cn) local skill
category: finance
what: "单笔交易复盘：把一笔已结束的交易从头到尾拆开——当时的信息、买入理由、风险回报、入场时机、执行偏差、离场决定、下次怎么改，形成一篇可回看的复盘卡。"
use_when:
  - "「复盘一下我这笔亏得最惨的交易」「这笔为什么亏」"
  - "建立自己的错误案例库"
not_for:
  - "预测下一笔"
  - "大段泛泛而谈的总结"
triggers:
  - "复盘一下这笔交易"
  - "这笔为什么亏"
  - "我错在哪"
skill_path: ~/.today/skills/user/trade-postmortem/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-trade-postmortem.git ~/.today/skills/user/trade-postmortem
commands:
  - "读 references/upstream-skill.md 的完整流程（yennanliu/InvestSkill）"
input: "一笔交易的全部细节（文字或截图描述）"
output: "复盘卡 + 1 条新规则"
runtime: "纯提示词"
upstream: https://github.com/yennanliu/InvestSkill
upstream_stars: "309"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [yennanliu/InvestSkill](https://github.com/yennanliu/InvestSkill)（2026-12-28：309 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-trade-postmortem.git ~/.today/skills/user/trade-postmortem
```

说「复盘一下我上周亏得最多的那笔」，再把细节贴出来。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词（上游为 Markdown 文档）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[yennanliu/InvestSkill](https://github.com/yennanliu/InvestSkill)

## 许可证

MIT，见 `LICENSE`。
