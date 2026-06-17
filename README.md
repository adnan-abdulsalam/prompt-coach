# Prompt Coach 🧭

A small **Claude Code skill** that turns a rough, vague prompt into a clear, well-structured
one — and briefly explains what it improved, so you learn to write better prompts yourself.

A good result starts with a good prompt. This skill makes that easy for beginners.

Built by **Adnan Abdul Salam** as a learning project.
Portfolio: https://adnan-abdulsalam.github.io

## What it does
Give it a rough request like *"write an email to my boss"* and it rewrites it into a strong
prompt using a simple anatomy: **Role · Context · Task · Format · Constraints · Example** —
then lists what it changed.

## Install
1. Copy `SKILL.md` into a folder named `prompt-coach` inside your Claude Code skills directory:
   ```
   ~/.claude/skills/prompt-coach/SKILL.md
   ```
   (On Windows that's `C:\Users\<you>\.claude\skills\prompt-coach\SKILL.md`.)
2. Restart Claude Code so it loads the new skill.
3. Use it — type `/prompt-coach`, or just say *"improve this prompt: …"*.

## Example
**Rough prompt:** `summarize this article`

**Improved prompt:**
> You are a helpful assistant. Summarize the article below for a busy reader who hasn't seen
> it. Give 5 bullet points covering the key facts, in simple English with no jargon, then add
> one sentence on why it matters. Article: [paste the article here]

**What it improved:** added the audience, a clear format (5 bullets + 1 sentence), the tone
(simple English), and where to paste the article.

## License
Free to use and adapt.
