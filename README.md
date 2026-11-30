# Claude Skills

My personal collection of skills for [Claude](https://claude.ai): instructions that teach Claude how to do a specific task the same way every time.

## Skills

### Study Skills

| Skill | What it does |
|-------|--------------|
| [`course-lesson-slides`](Study%20Skills/course-lesson-slides/SKILL.md) | Turns uploaded course material (lecture slides, textbook or zyBooks sections, lab sheets) into a complete chat summary plus an interactive slide-by-slide lesson with step-through examples, quick checks, exercises and optional Arabic notes. |

#### course-lesson-slides

Upload a chapter, lecture or lab and ask Claude to explain it, summarize it, or "start chapter N". Claude will:

1. **Read all of the material**, including content hidden in images (diagrams, tables, code screenshots), and check it is the right file.
2. **Act as the course professor** and adapt to the course type:
   - **Programming / data structures / algorithms:** code-tracing players, animated operations, complexity tables
   - **Math:** step-by-step solutions with "why this step" notes, LaTeX formulas, interactive calculators
   - **Theory / software engineering:** comparisons, diagrams, scenario-based checks
   - **Labs:** every task solved with complete code, plus type-and-run tools
3. **Write a chat summary** that misses no detail, with exercises and full verified solutions, ending in a revision summary.
4. **Build an interactive lesson** (25–45 slides) with:
   - **"The idea" and "Example" cards:** each concept is explained first, then its example in a separate card
   - **Step-through examples:** walk through an algorithm one move at a time
   - **Quick checks** every few slides, with a hint, the reason for the right answer, and **why each wrong option is wrong**
   - **Arabic notes:** short Arabic explanations of hard terms, with a toggle to show or hide them
   - **Mark for review:** bookmark slides to come back to
   - **Outline sidebar** (iPad and laptop) with search and section progress, or a **contents sheet** on phone with filters (All, Not seen, Checks, Marked)
   - **Finish screen** with a score ring, progress bars per section, and a "Review before the quiz" list
   - Saved progress, light and dark mode, and a phone-friendly layout

It can also make an **exam pack** (T/F, MCQ, matching questions with an answer key) on request.

#### Screenshots

These come from a sample lesson on stacks built with the skill's engine: [`examples/stacks-demo-lesson.html`](examples/stacks-demo-lesson.html). Download it and open it in a browser to try it.

**Concept slide:** "The idea" card with an Arabic note, then a separate example card. The sidebar shows the lesson outline and progress.

![Concept slide with outline sidebar and Arabic note](images/01-concept.png)

**Step-through examples:** press Step to walk through an algorithm one move at a time, with a note explaining each step.

![Step-through player showing push and pop on a stack](images/02-step-through.png)

**Quick checks:** exam-style questions with instant feedback, the reason for the right answer, and why each other option is wrong.

![Quick check with feedback and why-not-the-others](images/03-quick-check.png)

**Finish screen:** your score, progress per section, what to review before the quiz, and the key points.

![Finish screen with score ring and review list](images/04-finish.png)

**On a phone:** made for studying on a phone or iPad, in light or dark mode, with a contents sheet to jump to any slide.

<p>
  <img src="images/05-phone-dark.png" alt="Lesson slide on a phone in dark mode" width="280">
  &nbsp;&nbsp;
  <img src="images/06-phone-contents.png" alt="Lesson contents sheet on a phone" width="280">
</p>

## Folder structure

```
Skills/
├── README.md
├── Study Skills/
│   └── course-lesson-slides/
│       └── SKILL.md
├── examples/
│   └── stacks-demo-lesson.html
└── images/
    └── screenshots used in this README
```

## How to use

Each skill is a folder with a `SKILL.md` file. Its header tells Claude the skill's name and when to use it:

```markdown
---
name: skill-name
description: When Claude should use this skill
---

Instructions for Claude...
```

- **Claude.ai:** upload the skill in Settings → Capabilities → Skills.
- **Claude Code:** copy the skill folder into `~/.claude/skills/`, for example `~/.claude/skills/course-lesson-slides/SKILL.md`.

## Author

[0xBasem](https://github.com/0xBasem)
