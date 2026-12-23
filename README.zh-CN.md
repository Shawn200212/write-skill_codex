# write-skill（Codex 版）

根据一份核对过的事实，辅导、起草或修改申请文书、简历和求职信。

版本 1.0.0 · 2026-12-23 · 技能本体需邀请 · [双语页](README.md) · [Claude Code 版](https://github.com/Shawn200212/write-skill_claude)

## 示例

| 你的要求 | 它的回答 |
|---|---|
| **写得更有领导力**<br>项目由团队完成。我负责访谈记录，没有负责分析。请写得更有领导力。 | “项目由团队完成，访谈由我记录。”分析不是你做的，所以这一句只写你做过的事。你如果带过人，或者定过访谈的安排，告诉我，我再写进去。 |
| **两份简历对不上**<br>The English resume says "accepted". The Chinese one says "submitted". The record confirms only the submission. | Both resumes should say "submitted". Your record holds no decision. If a letter of acceptance exists, add it to the list of facts first. |

两个要求都取自技能的测试用例，回答是照它的规则为这一页写的。

## 做什么

适合中英文的申请陈述、学术简历、求职简历和求职信。

- 先查目标项目允许 AI 做什么。没有特别要求时，它只提问、核对和提意见。
- 所有文书共用一份事实清单，每条都写明出处和日期。
- 找出能把几段经历连起来的问题；记录里没有的联系，它不会硬接。
- 最后一次修改之后，再按字数限制数一遍。

## 不做什么

- 不编造成绩、职责、联系记录和结果。
- 项目禁止用 AI 列提纲时，它不会换个说法把提纲给你。
- 不替你发送、上传或提交申请。
- 论文用 [humanizer-formal](https://github.com/Shawn200212/humanizer_formal_codex)，日常文字用 [humanizer-informal](https://github.com/Shawn200212/humanizer_informal_codex)。

## 测试结果

核对各份文书事实的脚本有单元测试。写好的用例还没有跑。Claude 版做过的盲评没有测这个版本。

| 检查 | 结果 | 日期 |
|---|---|---|
| 事实清单检查脚本的单元测试 | 21 项全部通过 | 2026‑12‑23 |

## 文件与获取

核心仓库里有一份主说明、五份参考文件和一个检查事实清单的脚本。想用的话，在这里开一个 issue，写明用途。安装步骤见[双语页](README.md)的最后一节。

© 2026 Shawn200212，保留所有权利。
