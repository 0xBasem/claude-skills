# Claude Skills

My personal collection of skills for [Claude](https://claude.ai): instructions that teach Claude how to do a specific task the same way every time.

## Skills

### Study Skills

| Skill | What it does |
|-------|--------------|
| [`course-lesson-slides`](Study%20Skills/course-lesson-slides-skill.md) | Turns uploaded course material (lecture slides, textbook or zyBooks sections, lab sheets) into a complete chat summary plus an interactive slide-by-slide lesson with step-through examples, quick checks and exercises. |

#### course-lesson-slides

Upload a chapter, lecture or lab and ask Claude to explain it, summarize it, or "start chapter N". Claude will:

1. **Read all of the material**, including content hidden in images (diagrams, tables, code screenshots), and check it is the right file.
2. **Act as the course professor** and adapt to the course type:
   - **Programming / data structures / algorithms:** code-tracing players, animated operations, complexity tables
   - **Math:** step-by-step solutions with "why this step" notes, LaTeX formulas, interactive calculators
   - **Theory / software engineering:** comparisons, diagrams, scenario-based checks
   - **Labs:** every task solved with complete code, plus type-and-run tools
3. **Write a chat summary** that misses no detail, with exercises and full verified solutions, ending in a revision summary.
4. **Build an interactive lesson** (25–45 slides) with a progress bar, quick checks every few slides, a score on the finish slide, light/dark mode, and a phone/iPad-friendly layout.

It can also make an **exam pack** (T/F, MCQ, matching questions with an answer key) on request.

#### Screenshots

These come from a sample lesson on stacks built with the skill's engine: [`examples/stacks-demo-lesson.html`](examples/stacks-demo-lesson.html). Download it and open it in a browser to try it.

**Concept slides:** one idea per slide, with a definition box and a separate example.

![Concept slide](images/01-concept.png)

**Step-through examples:** press Step to walk through an algorithm one move at a time, with a "why" note for each step.

![Step-through player showing push and pop on a stack](images/02-step-through.png)

**Quick checks:** exam-style questions every few slides, with instant feedback and the reason for the right answer.

![Quick check with feedback](images/03-quick-check.png)

**Finish slide:** your score, the questions to review, the key points and the textbook reading.

![Finish slide with score and key points](images/04-finish.png)

**Phone and dark mode:** made for studying on a phone or iPad.

<img src="images/05-phone-dark.png" alt="Lesson on a phone in dark mode" width="300">

## Folder structure

```
Skills/
├── README.md
├── Study Skills/
│   └── course-lesson-slides-skill.md
├── examples/
│   └── stacks-demo-lesson.html
└── images/
    └── screenshots used in this README
```

## How to use

Each skill is a Markdown file with a header that tells Claude its name and when to use it:

```markdown
---
name: skill-name
description: When Claude should use this skill
---

Instructions for Claude...
```

Upload the skill to Claude (Settings → Capabilities → Skills), or for Claude Code, place it as `~/.claude/skills/<skill-name>/SKILL.md`.

## Author

[0xBasem](https://github.com/0xBasem)
