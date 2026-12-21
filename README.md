# Advisory council

A Claude skill that stress-tests a decision, plan or idea before you commit to it.

Five advisors each give their view on their own, without seeing the others:
- **Skeptic:** where it fails, hidden costs, the weakest assumption
- **First-principles thinker:** which assumptions to question, and whether it's the right problem
- **Growth strategist:** the upside or opportunity you might be missing
- **Outsider:** the naive questions and the jargon insiders take for granted
- **Executor:** what exactly happens on Monday morning

Then the answers are shuffled and ranked blind, and a chair gives the verdict:
- go, no-go or go-with-conditions, in one sentence
- why, and which advisors carried the argument
- the strongest objection and how to handle it
- kill criteria: what evidence would reverse the decision
- 3–5 next steps, the first one doable within 24 hours

Inspired by Andrej Karpathy's [llm-council](https://github.com/karpathy/llm-council), adapted to personas.

## Install

**Claude app (web or desktop)**
1. Download this repository as a ZIP (green **Code** button → **Download ZIP**) and unzip it.
2. Zip only the `advisory-council` folder, so the folder sits at the root of the ZIP.
3. In Claude, go to **Customize → Skills** and click **Add**, then upload that ZIP. Code execution must be turned on in settings.

**Claude Code**
Paste this into Claude Code:
```text
Install the advisory-council skill from https://github.com/datawithmariia/advisory-council
```
Or copy the `advisory-council` folder into `~/.claude/skills/`.

**Any other AI chat**
Open `advisory-council/SKILL.md`, copy all of it into a new chat as your first message, then describe your decision. It's plain instructions, so it works anywhere. It works best in Claude.

## Use
Start a new chat and type something like:
> Convene the council: should I move from BI to data engineering this year?

## Good to know
One model playing all five roles shares the same blind spots. For a high-stakes call, also ask a person or a second model.

## Privacy
Nothing is sent to me or stored anywhere else. The skill runs inside your AI chat, so what you write is processed by that chat's provider (Anthropic, if you use Claude), like anything else you write there.

## More skills
[data-career-skills](https://github.com/datawithmariia/data-career-skills): find which data career path fits you.

## About
Made by Mariia Samsonova ([@datawithmariia](https://www.linkedin.com/in/mariiasamsonova/)). I post about data and AI on LinkedIn, X, Instagram and Threads.

Feedback and ideas are welcome: open an issue.

Licence: MIT
