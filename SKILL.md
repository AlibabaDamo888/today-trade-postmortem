---
name: trade-postmortem
description: "单笔交易复盘：把一笔已结束的交易从头到尾拆开——当时的信息、买入理由、风险回报、入场时机、执行偏差、离场决定、下次怎么改，形成一篇可回看的复盘卡。用户说「复盘一下这笔交易」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, WebFetch"
---

# trade-postmortem（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「复盘一下我这笔亏得最惨的交易」「这笔为什么亏」
- **用**：建立自己的错误案例库
- **不用**：预测下一笔
- **不用**：大段泛泛而谈的总结

## 怎么做

1. 输入交易细节：入场/出场、时间、当时看到的信息、理由、情绪、计划与例外。
2. 按「计划里是什么 → 实际做了什么 → 差异 → 教训 → 下次的一条规定」写。
3. 最后给 1 条可检查的规则（如「突破后回踩 <2% 再进」）。

## 规则

- 必须区分「计划」与「临场改变」。
- 亏损归因要具体到动作，不说「运气不好」。
