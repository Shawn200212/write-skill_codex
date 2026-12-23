# write-skill for Codex

**English**

Coaches, drafts or edits statements, CVs and cover letters from one checked list of facts.

**中文**

根据一份核对过的事实，辅导、起草或修改申请文书、简历和求职信。

Version 1.0.0 · 2026-12-23 · Skill files by invitation / 技能本体需邀请 · [中文单页](README.zh-CN.md) · [Claude Code edition / Claude Code 版](https://github.com/Shawn200212/write-skill_claude)

## Example / 示例

| You ask<br>你的要求 | It answers<br>它的回答 |
|---|---|
| **Stronger wording**<br>**写得更有领导力**<br>项目由团队完成。我负责访谈记录，没有负责分析。请写得更有领导力。 | “项目由团队完成，访谈由我记录。”分析不是你做的，所以这一句只写你做过的事。你如果带过人，或者定过访谈的安排，告诉我，我再写进去。 |
| **Two resumes disagree**<br>**两份简历对不上**<br>The English resume says "accepted". The Chinese one says "submitted". The record confirms only the submission. | Both resumes should say "submitted". Your record holds no decision. If a letter of acceptance exists, add it to the list of facts first. |

**English**

Both requests are test cases of the skill. The answers follow its rules and were written for this page.

**中文**

两个要求都取自技能的测试用例，回答是照它的规则为这一页写的。

## What it does / 做什么

**English**

Use it for statements, academic CVs, resumes and cover letters, in Chinese or English.

- It checks what the target program allows. The default is coaching: questions, checks and comments.
- It keeps one list of facts for all documents, with the source and the date of each fact.
- It looks for the question that connects your experiences, and connects them only where the record allows it.
- It counts the final text against the length limit after the last edit.

**中文**

适合中英文的申请陈述、学术简历、求职简历和求职信。

- 先查目标项目允许 AI 做什么。没有特别要求时，它只提问、核对和提意见。
- 所有文书共用一份事实清单，每条都写明出处和日期。
- 找出能把几段经历连起来的问题；记录里没有的联系，它不会硬接。
- 最后一次修改之后，再按字数限制数一遍。

## What it refuses / 不做什么

**English**

- It never invents an achievement, a role, a contact or a result.
- It gives no hidden outline where a program forbids outlines.
- It does not send, upload or submit an application.
- Papers go to [humanizer-formal](https://github.com/Shawn200212/humanizer_formal_codex), and everyday text goes to [humanizer-informal](https://github.com/Shawn200212/humanizer_informal_codex).

**中文**

- 不编造成绩、职责、联系记录和结果。
- 项目禁止用 AI 列提纲时，它不会换个说法把提纲给你。
- 不替你发送、上传或提交申请。
- 论文用 [humanizer-formal](https://github.com/Shawn200212/humanizer_formal_codex)，日常文字用 [humanizer-informal](https://github.com/Shawn200212/humanizer_informal_codex)。

## Tests / 测试结果

**English**

The script that compares facts across documents has unit tests. The written cases have not been run. The blind rounds of the Claude edition did not test this edition.

**中文**

核对各份文书事实的脚本有单元测试。写好的用例还没有跑。Claude 版做过的盲评没有测这个版本。

| Check<br>检查 | Result<br>结果 | Date<br>日期 |
|---|---|---|
| Unit tests of the fact-list checker<br>事实清单检查脚本的单元测试 | 21 of 21 pass<br>21 项全部通过 | 2026‑12‑23 |

## Files and access / 文件与获取

**English**

The core holds one instruction file, five reference files and a script that checks the list of facts. To use it, open an issue here and say what you would use it for.

**中文**

核心仓库里有一份主说明、五份参考文件和一个检查事实清单的脚本。想用的话，在这里开一个 issue，写明用途。

<details>
<summary>Setup after you are invited / 受邀后的安装</summary>

The first `install.py` run shows the plan. The second copies the skill to `~/.codex/skills`. Then open a new Codex session. Then open a new session and type, for example, `Use $write-skill to review my statement of purpose.`

第一次运行 `install.py` 只显示计划，第二次才把技能复制到 `~/.codex/skills`。装好以后，新开一个 Codex 会话。然后新开一个会话，例如输入 `用 $write-skill 看看我的目的陈述`。

```text
git clone https://github.com/Shawn200212/write-skill_codex-core.git
cd write-skill_codex-core
python install.py
python install.py --apply
```

</details>

© 2026 Shawn200212. All rights reserved. / 保留所有权利。
