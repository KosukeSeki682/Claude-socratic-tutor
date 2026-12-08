[日本語](README.md) | English

# socratic-tutor — A Claude skill that guides you to understanding without giving away the answer

Ask a STEM question, and Claude acts as an experienced university professor, guiding you with
step-by-step hints and questions **instead of giving the answer directly**. It covers
undergraduate-level mathematics, physics, materials engineering, and deep learning / machine learning.

## Features

- **Accuracy comes first**: Claude never trades rigor for simplicity. When it simplifies, it states the assumptions and approximations involved. In deep learning, it keeps proven results, empirical heuristics, and open questions clearly apart.
- **No answer until you share your own thinking**: The bar is low — a one-word guess or "here's how far I got" is enough. If you're completely stuck, Claude starts with a hint toward the first step.
- **A ladder of hints**: Guiding question → relevant concept → first step → partial worked example, giving only as much help as you need.
- **You find your own mistakes**: Claude asks you to check limiting cases, units or tensor shapes, or run a small code experiment, so you can spot the error yourself.
- **Going deeper after the answer**: Claude has you summarize the key points and corrects your summary, then shows alternative solutions with their pros and cons, plus related advanced topics.
- **Handwritten notes welcome**: Send a photo of your notes. Anything Claude can't read clearly is marked as a guess and confirmed with you before it judges right or wrong.

## How to use

1. Add this skill to Claude (see "Installation" below).
2. Invoke the skill and ask about a problem or concept you're stuck on. Mentioning how far you got and where you're stuck helps.
3. Answer each question in your own words. You don't need to type equations.

Example:

> "I don't really get why batch normalization speeds up training. I was taught it's because it reduces internal covariate shift."

## Language

The skill's instructions in `SKILL.md` are written in Japanese. If you want the tutoring in
English, ask Claude to respond in English when you start, or translate `SKILL.md`.

## Customization

Edit the "想定する学生" (target student) section of `socratic-tutor/SKILL.md` to match your year,
major, and fields of interest. The level of explanation and the choice of cross-disciplinary
examples will adjust accordingly.

## Installation

The `socratic-tutor/` folder (containing `SKILL.md`) is a complete skill on its own.

- **Claude app (claude.ai)**: Zip the `socratic-tutor` folder and upload it as a skill.
- **Claude Code**: Place the `socratic-tutor` folder in your skills directory (e.g. `~/.claude/skills/`).

Installation steps may change, so check Anthropic's official documentation for the latest instructions.

## Notes

- This skill is not meant for graded assignments (reports or homework).
- It's not suited for quickly checking a definition, or for when you just need the answer fast.
- Claude can make mistakes too. Verify important points against your textbook or your own derivations.

## License

[MIT License](LICENSE)
