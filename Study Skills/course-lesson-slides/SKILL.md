---
name: course-lesson-slides
description: Turn uploaded course material (lecture slides, textbook or zyBooks sections, lab sheets, any course or subject) into a complete chat summary that misses no detail plus an interactive slide-by-slide lesson artifact with step-through examples, quick checks and exercises. Use whenever the user uploads a chapter, unit, section, lecture or lab and asks to explain, summarize, study, revise, "start chapter N", "do the same for", or make it interactive, even if they don't say "slides".
---

# Course Lesson Slides

For each chapter, section, lecture or lab the user uploads, produce two things:

1. **A chat summary** that misses no detail from the material, summarized but explained.
2. **An interactive slide-by-slide lesson** published as an artifact, built from the engine template at the end of this file.

The user studies from both, often on an iPad or phone, the night before a quiz. Completeness and accuracy matter more than polish: a missing definition or a guessed formula costs marks, and a beautiful page with thin content is worse than a plain one with everything in it.

If the user has saved preferences for a specific course (memory or project instructions), they override the defaults here. Examples: exact wording from the slides only, a fixed number of exercises, a particular exercise numbering.

## Step 1: Read all of the material, and check it is the right file

Read everything before writing anything. Slide decks hide content in images: diagrams, tables, code screenshots, and examples.

- **PDF:** run `pdftotext -layout`, and also count words per page (`pdftotext -f N -l N`). Pages with few words but images need to be rendered (`pdftoppm -r 55 -png`) and actually looked at; contact sheets of several pages are efficient.
- **PPTX:** use python-pptx for text, tables and picture counts per slide, and render if needed.
- **DOCX:** use `pandoc -t plain`. **XLSX:** use openpyxl.
- **Check that it is the file the user meant.** The title page should match the requested chapter. Watch for an upload that is a copy of another chapter (compare checksums) and for truncated exports, such as a 2-page file that should have 70 pages. If something is wrong, say exactly what you found and ask for the right file instead of improvising content.
- **Never guess** an unreadable formula, symbol, number or line of code. Ask for a clearer screenshot or copy.

## Step 2: Act as the course professor and pick the course type

Open your answer as if you were the professor of that course, using the course code and name if known. Then add what the course type needs:

| Course type | Chat summary adds | Lesson adds |
|---|---|---|
| **Programming / data structures / algorithms** | For each structure or algorithm: what it is, how it works step by step, the code from the material, best/average/worst time and space complexity, when to use it vs alternatives | Code-tracing players that highlight the current line and show variable values; animations of operations (insert/delete/traverse/sort/probe); a complexity table slide |
| **Math (calculus, linear algebra, ODEs, discrete math)** | Every definition, theorem with its conditions, method, and formula in clean LaTeX; each method with when to use it, steps, a worked example, and common mistakes; a "which technique do I use?" table | Step-by-step solution players with "why this step" notes; calculators/visuals that fit (truth tables, Venn, div/mod, Euclid, row reduction, slope fields, phase portraits); MathJax rendering |
| **Theory / software engineering / humanities-style** | Definitions, lists, classifications, examples, case studies, class activities with model answers | Switchers to compare related ideas, small diagrams, scenario-based "which one is this?" checks, matching activities |
| **Labs** | Objectives; every given class or method explained line by line with edge cases; **every task solved** with complete code that fits the given signatures, with a trace and its complexity | Type-values-and-run tools (build a BST/heap, hash keys into a table, run a recursion trace); a practice lab quiz with solutions |

## Step 3: Write the chat summary

- Follow the material's own order and headings, so the user can match it against the slides. You may regroup slightly where it makes things clearer.
- **Explain each concept first, then give its example separately.** Don't blend them.
- Keep the material's terminology. If you add an example that is not in the material, say so ("for instance" or "not from the slides").
- **Tables** work best for comparisons (A vs B, pros/cons, complexities). Use lists for steps and properties.
- **Exercises**, when the material has them or the user asks:
  - First, a part with the selected questions written out in full, using their original numbering (e.g. 2.4.5(a)).
  - Then a separate part with full, verified solutions: substitute back, check with a small case, or run the code.
- End with a **revision summary** (key points, formulas, or code patterns) and the **textbook reading** if the material names one.

## Step 4: Build the interactive lesson

The engine template at the end of this file already handles everything around the content:
- **Layout:** a calm study layout; a header with progress; on iPad and laptop a sidebar outline with search, section progress and a "Marked for review" list; on phone a contents sheet with search and filters (All, Not seen, Checks, Marked).
- **Study tools:** mark for review, an Arabic notes toggle, and the quick-check flow.
- **Finish screen:** a score ring, mastery bars per section, and a review list.
- **Everything else:** saved progress, light and dark mode, and phone layout.

You only write content.

1. Copy the template into the scratchpad as a new file (e.g. `ics202-heaps.html`). Edit only the marked `LESSON`, `S` and `AFTER` block, plus optional `<template id="dg-…">` diagrams.
2. Set `<title>` to a short name such as `ICS 202 Heaps`. Fill `LESSON`:
   - `key`: a unique id, so lessons don't share saved progress
   - `crumb`: e.g. `ICS 202 · Unit 11`
   - `name`: the lesson topic
   - `sections`: mirroring the material's main parts
   - `keyPoints`
   - `reading`
   - `arSummary`: optional
3. **Content slides:** one idea per slide; a typical chapter is 25–45 slides.
   - `idea`: the concept, in "The idea" card.
   - `ex`: the example, in a separate "Example" card. Explain the concept first, then the example; never blend them.
   - `b`: anything else (tables, steps, diagrams, a step-player host).
   - `t`: the small label above the title (e.g. "Heuristic 6 of 10").
   - `h`: the title. The first slide gets `hero:true`.
4. **Arabic notes:** `ar:{h:'term in Arabic', t:'short Arabic explanation'}` on slides with hard terms, and on quick checks. Add them when the user wants bilingual notes. Keep them short and accurate, and keep the English term as the main one. The toggle only appears when at least one slide has a note.
5. **Quick checks:** put one every 3–6 slides, in the style of the user's real exams: scenarios, "BEST/MOST" wording, plausible distractors, and tracing or computing questions.
   - `q`: the question
   - `o`: 4 options
   - `a`: the index of the correct one
   - `why`: why it's right
   - `whyNot:{index:'reason'}`: one reason for each wrong option, because seeing why the distractors fail is what makes the check teach
   - `hint`: optional, a nudge without the answer
   - `ar`: optional
6. **Exercises:** a question slide ("try it on paper, then press Next"), followed by a separate solution slide.
7. **The last slide** is `{s:<last section>, t:'Finish', finish:true}`. The finish screen builds itself.
8. **Interactivity:** use `stepPlayer(host, steps)` for worked examples, proofs, algorithm traces and code traces. A step's `show` can be a function, so it can draw an SVG of the array or tree at that step. Put custom tools in `AFTER` hooks.
   - In SVG, use the classes `bx`, `ln`, `hl` and `lb`, so colors follow the theme. Never hard-code colors.
   - For code, use `<pre class="code">`, with `<span class="hl">` on the current line.
9. **Math:** keep the two MathJax lines in the head, and delete them for non-math courses.
   - Write `\\( … \\)` inline and `\\[ … \\]` display. Backslashes double inside JS strings (`\\frac`, `\\sum`).
   - Escape apostrophes inside single-quoted strings (`don\'t`).
10. **Test once** with Playwright (it is preinstalled):
    - Block external requests with `page.route(/^https/, r => r.abort())`.
    - Click through every slide at 390px and 1180px width, open the phone contents sheet, and answer one quick check.
    - Confirm there are no `pageerror` events and `document.documentElement.scrollWidth` equals the viewport width.
    - Take one screenshot to look at.
11. **Publish** with the Artifact tool (icon `book`). To update or redesign later, republish the **same file path**, so the user's link keeps working.

## Step 5: Reply

1. Write one line about the published lesson (don't paste the link).
2. Give the chat summary.
3. End with a short **"What I did"** list of the actions taken: files read, pages viewed as images, anything unreadable or missing, what was published.

## Optional: exam pack

If the user asks for practice questions or a quiz file:
- Match the style of any real quizzes they upload, such as T/F, MCQ and matching.
- Use a fixed number per chapter.
- Put the answer key on its own page, with a one-line reason tied to the material for each answer.
- Use the docx skill for a Word file.

## Engine template

Copy this exactly, then edit only the marked content block.

```html
<title>COURSE Lesson Name</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;600&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500&family=Newsreader:opsz,wght@6..72,500;6..72,600&display=swap">
<!-- MATH ONLY: keep the next two lines for math courses, delete them otherwise -->
<script>window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']]},svg:{fontCache:'global'},startup:{typeset:false}};</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg-full.js"></script>
<style>
:root{
  --bg:#F5F6F3; --side:#FBFBFA; --card:#FFFFFF; --soft:#F1F2EF; --ink:#1D2320; --muted:#5E6862; --line:#DFE3DD; --line2:#EEF0EC;
  --accent:#1E6B62; --accent-ink:#FFFFFF; --accent-soft:#E3EFEC; --accent-line:#9FC3BC; --ar-bg:#F7FBFA;
  --amber:#A8661B; --amber-dot:#D9A35B; --amber-soft:#FBF4EA; --amber-line:#EBD6B8; --amber-ink:#8A5414;
  --good:#2F7A4B; --good-soft:#E4F2E9; --good-line:#BFDCC9; --bad:#B0432F; --bad-soft:#F8E4DF; --bad-line:#EBC7BC; --track:#E6EAE4;
  --f-head:Newsreader,Georgia,serif; --f-body:Inter,system-ui,sans-serif; --f-mono:"JetBrains Mono",ui-monospace,Menlo,monospace; --f-ar:"IBM Plex Sans Arabic",Tahoma,sans-serif;
}
@media (prefers-color-scheme: dark){ :root:not([data-theme="light"]){
  --bg:#121614; --side:#161B19; --card:#1B211F; --soft:#222927; --ink:#E6ECE9; --muted:#9BA7A1; --line:#2E3733; --line2:#262E2B;
  --accent:#6CC3B6; --accent-ink:#0E1513; --accent-soft:#1E3632; --accent-line:#2F5D56; --ar-bg:#18282A;
  --amber:#E0A458; --amber-dot:#C78B3E; --amber-soft:#2C2418; --amber-line:#4A3A22; --amber-ink:#E8B676;
  --good:#6CCB92; --good-soft:#1A3326; --good-line:#2E5A41; --bad:#EE8C78; --bad-soft:#3A221D; --bad-line:#5E342B; --track:#2A322F; color-scheme:dark }}
:root[data-theme="dark"]{
  --bg:#121614; --side:#161B19; --card:#1B211F; --soft:#222927; --ink:#E6ECE9; --muted:#9BA7A1; --line:#2E3733; --line2:#262E2B;
  --accent:#6CC3B6; --accent-ink:#0E1513; --accent-soft:#1E3632; --accent-line:#2F5D56; --ar-bg:#18282A;
  --amber:#E0A458; --amber-dot:#C78B3E; --amber-soft:#2C2418; --amber-line:#4A3A22; --amber-ink:#E8B676;
  --good:#6CCB92; --good-soft:#1A3326; --good-line:#2E5A41; --bad:#EE8C78; --bad-soft:#3A221D; --bad-line:#5E342B; --track:#2A322F; color-scheme:dark }
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 var(--f-body)}
h1,h2,h3{margin:0;text-wrap:balance}
p{margin:0} ul,ol{margin:0;padding-left:22px} li+li{margin-top:6px} b{font-weight:700}
button,input{font:inherit;color:inherit}
button:focus-visible,input:focus-visible,a:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
a{color:var(--accent)}
code{font-family:var(--f-mono);font-size:.86em;background:var(--soft);padding:1px 5px;border-radius:4px}
pre.code{margin:0;font:14px/1.6 var(--f-mono);background:var(--soft);border:1px solid var(--line);border-radius:10px;padding:12px 14px;overflow-x:auto}
pre.code .hl{display:block;background:var(--accent-soft);margin:0 -14px;padding:0 14px;box-shadow:inset 3px 0 var(--accent)}
.mono{font-family:var(--f-mono)} .muted{color:var(--muted)}
.lbl{font:600 12px/1.3 var(--f-body);letter-spacing:.04em;text-transform:uppercase;color:var(--muted)}
.eyebrow{font:500 12px/1.3 var(--f-mono);letter-spacing:.06em;text-transform:uppercase;color:var(--accent)}
.eyebrow.amber{color:var(--amber)}

/* header */
.top{position:sticky;top:0;z-index:6;background:var(--card);border-bottom:1px solid var(--line);
  padding:calc(10px + env(safe-area-inset-top,0px)) max(20px,env(safe-area-inset-right,0px)) 10px max(20px,env(safe-area-inset-left,0px));display:flex;align-items:center;gap:14px}
.top .title{display:flex;flex-direction:column;gap:1px;flex:1;min-width:0}
.top .title .crumb{font:500 11px var(--f-mono);letter-spacing:.06em;text-transform:uppercase;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.top .title .name{font-weight:600;font-size:15px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.prog{display:flex;align-items:center;gap:10px}
.prog .bar{width:150px;height:6px;border-radius:3px;background:var(--track);overflow:hidden}
.prog .bar i{display:block;height:100%;width:0;background:var(--accent);transition:width .3s}
.prog .n{font:500 13px var(--f-mono);color:var(--muted);white-space:nowrap}
.pill{height:44px;min-width:44px;padding:0 14px;border-radius:22px;border:1px solid var(--line);background:var(--card);font-weight:600;font-size:14px;display:inline-flex;align-items:center;justify-content:center;gap:8px;cursor:pointer}
.pill[aria-pressed="true"]{background:var(--accent-soft);border-color:var(--accent-line);color:var(--accent)}
.pill .ar{font-family:var(--f-ar);font-size:16px}
.only-phone{display:none}
@media (max-width:899px){
  .top{flex-wrap:wrap;gap:10px}
  .prog{order:5;width:100%} .prog .bar{flex:1;width:auto}
  .only-phone{display:inline-flex} .pill .wide{display:none}
}

/* layout */
.layout{display:grid;grid-template-columns:300px minmax(0,1fr);min-height:calc(100vh - 66px)}
@media (max-width:899px){.layout{grid-template-columns:1fr}}
.side{padding:18px 14px 110px;display:flex;flex-direction:column;gap:12px}
.side-wrap{position:sticky;top:66px;align-self:start;height:calc(100vh - 66px);overflow:auto;background:var(--side);border-right:1px solid var(--line)}
@media (max-width:899px){.side-wrap{display:none}}
.search{display:flex;align-items:center;gap:8px;height:44px;padding:0 12px;border:1px solid var(--line);border-radius:10px;background:var(--card)}
.search input{border:0;outline:none;background:transparent;width:100%;font-size:14px}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chip{height:34px;padding:0 12px;border-radius:17px;border:1px solid var(--line);background:var(--card);font-size:13px;font-weight:500;cursor:pointer}
.chip[aria-pressed="true"]{background:var(--ink);color:var(--card);border-color:var(--ink)}
.sec{border-radius:10px}
.sec.cur{background:var(--card);border:1px solid var(--line)}
.sec-h{display:flex;align-items:center;gap:10px;width:100%;min-height:44px;padding:0 10px;border:0;background:none;text-align:left;cursor:pointer;font-size:14px;font-weight:600}
.sec-h .c{margin-left:auto;font:500 12px var(--f-mono);color:var(--muted)}
.item{display:flex;align-items:center;gap:8px;width:100%;min-height:36px;padding:4px 10px 4px 38px;border:0;background:none;text-align:left;cursor:pointer;font-size:13px;color:var(--muted);border-radius:6px}
.item:hover{color:var(--ink)}
.item[aria-current="true"]{background:var(--accent-soft);color:var(--accent);font-weight:600}
.item .t{margin-left:auto;font-size:11px;color:var(--amber);white-space:nowrap}
.item .seen{width:6px;height:6px;border-radius:50%;background:var(--accent);flex:none;margin-left:-14px;margin-right:8px}
.marked{border-radius:10px;background:var(--amber-soft);border:1px solid var(--amber-line);padding:12px;display:flex;flex-direction:column;gap:4px}
.marked .lbl{color:var(--amber-ink)}
.marked button{border:0;background:none;text-align:left;padding:6px 0;cursor:pointer;color:var(--ink);font-size:13px}
.empty{font-size:13px;color:var(--muted);padding:6px 10px}

/* phone contents sheet */
.sheet{position:fixed;inset:0;z-index:20;background:var(--bg);overflow:auto;
  padding:calc(14px + env(safe-area-inset-top,0px)) max(16px,env(safe-area-inset-right,0px)) calc(24px + env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px));display:flex;flex-direction:column;gap:12px}
.sheet-h{display:flex;align-items:center;justify-content:space-between}
.sheet-h h2{font:600 26px var(--f-head)}

/* main slide */
.main{padding:32px clamp(16px,4vw,52px) 120px;display:flex;justify-content:center;min-width:0}
.slide{width:100%;max-width:820px;display:flex;flex-direction:column;gap:18px;min-width:0}
.slide.anim{animation:in .25s ease-out} @keyframes in{from{opacity:.5;transform:translateY(6px)}to{opacity:1;transform:none}}
.slide-top{display:flex;align-items:center;justify-content:space-between;gap:10px}
.slide h1{font:600 clamp(28px,4.4vw,42px)/1.12 var(--f-head)}
.slide h1.hero{font-size:clamp(36px,6vw,56px)}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px 22px;display:flex;flex-direction:column;gap:12px;min-width:0}
.card .body{font-size:17px;line-height:1.65}
.ex-card .lbl{color:var(--amber)}
.ar-note{border:1px dashed var(--accent-line);background:var(--ar-bg);border-radius:10px;padding:10px 14px;font-family:var(--f-ar);font-size:15px;line-height:1.8}
.ar-note .h{display:block;font-weight:600;color:var(--accent);font-size:13px}
.grid2,.grid3{display:grid;gap:12px}.grid2{grid-template-columns:repeat(2,minmax(0,1fr))}.grid3{grid-template-columns:repeat(3,minmax(0,1fr))}
@media (max-width:640px){.grid2,.grid3{grid-template-columns:1fr}}
.box{background:var(--soft);border-radius:10px;padding:12px 14px;display:flex;flex-direction:column;gap:4px;min-width:0}
.box.hi{background:var(--accent-soft)} .box .k{font-weight:600} .box.hi .k{color:var(--accent)}
.def{background:var(--accent-soft);border-radius:10px;padding:12px 14px}
.steps{display:grid;gap:10px;counter-reset:s}.steps>div{display:grid;grid-template-columns:32px minmax(0,1fr);gap:12px;align-items:start}
.steps>div::before{counter-increment:s;content:counter(s);width:28px;height:28px;border-radius:50%;background:var(--ink);color:var(--card);display:grid;place-items:center;font:700 13px var(--f-body)}
.tbl{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
table{border-collapse:collapse;width:100%;font-size:15px} th,td{text-align:left;padding:10px 12px;border-bottom:1px solid var(--line2);vertical-align:top}
th{font:600 11.5px var(--f-body);letter-spacing:.04em;text-transform:uppercase;color:var(--muted);background:var(--soft)} tr:last-child td{border-bottom:0}
.dg{overflow-x:auto;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:10px}
.dg svg{display:block;width:100%;height:auto;min-width:300px;max-width:680px;margin-inline:auto}
svg text{font-family:var(--f-body);fill:var(--ink);font-size:14px}
svg .bx{fill:var(--card);stroke:var(--ink);stroke-width:1.3} svg .ln{stroke:var(--ink);stroke-width:1.3;fill:none}
svg .hl{fill:var(--accent-soft);stroke:var(--accent);stroke-width:2.2} svg .lb{fill:var(--accent);font-size:13px}
.ctl{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.ctl button{height:44px;padding:0 16px;border-radius:22px;border:1px solid var(--line);background:var(--card);font-weight:600;font-size:14px;cursor:pointer}
.ctl button:disabled{opacity:.4;cursor:default}
.note{background:var(--soft);border-radius:10px;padding:10px 14px;min-height:46px;font-size:15px}
input.in{font:15px var(--f-mono);height:44px;padding:0 12px;border:1px solid var(--line);border-radius:10px;background:var(--soft);min-width:0;width:100%}

/* quick check */
.qwrap{display:grid;grid-template-columns:minmax(0,1.25fr) minmax(0,1fr);gap:28px;align-items:start}
@media (max-width:899px){.qwrap{grid-template-columns:1fr}}
.qwrap h1{font-size:clamp(24px,3.4vw,32px);line-height:1.22}
.opts{display:flex;flex-direction:column;gap:10px}
.opt{display:flex;align-items:center;gap:14px;min-height:58px;padding:10px 16px;border-radius:12px;border:1px solid var(--line);background:var(--card);text-align:left;cursor:pointer;font-size:16px;font-weight:500}
.opt:hover:not(:disabled){border-color:var(--accent)}
.opt .let{width:32px;height:32px;flex:none;border-radius:8px;display:grid;place-items:center;font:600 14px var(--f-mono);background:var(--soft)}
.opt .tg{margin-left:auto;font-size:13px;font-weight:600;white-space:nowrap}
.opt.right{border:2px solid var(--good);background:var(--good-soft)} .opt.right .let{background:var(--good);color:var(--card)} .opt.right .tg{color:var(--good)}
.opt.wrong{border:2px solid var(--bad);background:var(--bad-soft)} .opt.wrong .let{background:var(--bad);color:var(--card)} .opt.wrong .tg{color:var(--bad)}
.opt:disabled{cursor:default;color:var(--ink)}
.hint{border:1px dashed var(--line);background:var(--side);border-radius:14px;padding:20px;display:flex;flex-direction:column;gap:8px;color:var(--muted)}
.fb{border-radius:14px;padding:20px 22px;display:flex;flex-direction:column;gap:12px}
.fb.ok{background:var(--good-soft);border:1px solid var(--good-line)} .fb.no{background:var(--bad-soft);border:1px solid var(--bad-line)}
.fb .h{font-size:18px;font-weight:700} .fb.ok .h{color:var(--good)} .fb.no .h{color:var(--bad)}
.fb .others{display:flex;flex-direction:column;gap:6px;padding-top:10px;border-top:1px solid var(--line)}
.fb .ar-note .h{font-size:13px;color:var(--accent)}
.dots{display:flex;gap:6px;align-items:center}
.dots span{width:22px;height:8px;border-radius:4px;background:var(--track)}
.dots span.ok{background:var(--good)} .dots span.no{background:var(--amber-dot)} .dots span.cur{outline:2px solid var(--ink);outline-offset:2px}

/* finish */
.fin{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:24px;align-items:start}
@media (max-width:899px){.fin{grid-template-columns:1fr}}
.score{display:flex;align-items:center;gap:24px;flex-wrap:wrap}
.score svg text{font:700 28px var(--f-body);fill:var(--ink)}
.mast{display:grid;grid-template-columns:minmax(0,150px) minmax(0,1fr) 44px;gap:10px 14px;align-items:center;font-size:14px}
.mast .b{height:8px;border-radius:4px;background:var(--track);overflow:hidden} .mast .b i{display:block;height:100%;background:var(--accent)} .mast .b i.mid{background:var(--amber-dot)}
.rev{background:var(--amber-soft);border:1px solid var(--amber-line)} .rev .lbl{color:var(--amber-ink)}
.rev button{display:flex;flex-direction:column;gap:2px;width:100%;text-align:left;border:0;border-radius:10px;background:var(--card);padding:12px 14px;cursor:pointer}

/* bottom bar */
.nav{position:fixed;left:0;right:0;bottom:0;z-index:7;background:var(--card);border-top:1px solid var(--line);
  padding:10px max(16px,env(safe-area-inset-right,0px)) calc(10px + env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px))}
.nav .in{max-width:1180px;margin:0 auto;display:flex;align-items:center;gap:12px}
@media (min-width:900px){.nav{left:300px}}
.btn{height:48px;padding:0 22px;border-radius:24px;border:1px solid var(--line);background:var(--card);font-weight:600;font-size:15px;cursor:pointer}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn:disabled{opacity:.4;cursor:default}
.nav .mid{flex:1;text-align:center;font-size:13px;color:var(--muted);min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
@media (max-width:899px){.nav .btn{flex:1}.nav .btn.primary{flex:1.6}.nav .mid{display:none}}
@media (prefers-reduced-motion:reduce){.slide.anim{animation:none}*{transition:none!important}}
</style>

<header class="top">
  <button class="pill only-phone" id="openContents" aria-label="All slides"><svg width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M3 4.5h12M3 9h12M3 13.5h8"/></svg></button>
  <div class="title"><span class="crumb" id="crumb"></span><span class="name" id="lname"></span></div>
  <div class="prog"><div class="bar"><i id="pbar"></i></div><span class="n" id="pnum"></span></div>
  <button class="pill" id="arToggle" aria-pressed="true" hidden><span class="ar">ع</span><span class="wide">Arabic notes</span></button>
</header>
<div class="layout">
  <div class="side-wrap"><nav class="side" id="side" aria-label="Lesson outline"></nav></div>
  <main class="main"><article class="slide" id="slide" aria-live="polite"></article></main>
</div>
<div class="sheet" id="sheet" hidden role="dialog" aria-label="Lesson contents">
  <div class="sheet-h"><h2>Lesson contents</h2><button class="pill" id="closeContents">Close</button></div>
  <div id="sheetBody" style="display:flex;flex-direction:column;gap:12px"></div>
</div>
<div class="nav"><div class="in">
  <button class="btn" id="prev">← Back</button><span class="mid" id="nextName"></span><button class="btn primary" id="next">Next →</button>
</div></div>

<!-- Optional static diagrams: <template id="dg-NAME"><div class="dg"><svg viewBox="...">…</svg></div></template>, used in a slide as dg:'NAME' -->

<script>
(function(){
'use strict';
/* ===================== LESSON CONTENT: edit only this block ===================== */
var LESSON={
  key:'course-lesson-id',                         // unique per lesson (saved progress namespace)
  crumb:'COURSE 000 · Lecture N',
  name:'Lesson topic',
  sections:['Start','Part A','Part B','Finish'],  // section index = slide.s
  keyPoints:['First key point','Second key point'],
  arSummary:'',                                    // optional one-line Arabic summary for the finish screen
  reading:'Textbook, Chapter N'
};
/* Slide fields:
   s: section index · t: small label above the title · h: title
   idea: concept HTML ("The idea" card) · ar: optional Arabic note for a hard term ({h:'term', t:'explanation'} or a string)
   b: any extra HTML (tables, diagrams, step player host) · ex: example HTML (separate "Example" card) · dg: template id
   after: name of a hook in AFTER · steps: data for stepPlayer
   Quick check: q, o:[4 options], a: index, why, whyNot:{index:'reason'}, hint, ar
   Finish: {s:last, t:'Finish', finish:true} */
var S=[
  {s:0,t:'Lecture N',h:'Lesson title',hero:true,idea:'<p>What this lesson covers, in one or two lines.</p>'},
  {s:1,t:'Part A',h:'A concept',idea:'<p>Explain the concept first.</p>',ar:{h:'المصطلح',t:'شرح مختصر بالعربية'},ex:'<p>Then the example, separately.</p>'},
  {s:1,t:'Part A',h:'Step-through example',b:'<div id="player"></div>',after:'player',
    steps:[{show:'Line 1 of the working',why:'Why we do it'},{show:'Line 2',why:'Why'}]},
  {s:1,t:'Quick check',q:'Question text?',o:['Option A','Option B','Option C','Option D'],a:1,why:'Why B is right.',
    whyNot:{0:'Why A is wrong.',2:'Why C is wrong.',3:'Why D is wrong.'},hint:'A nudge, without the answer.'},
  {s:2,t:'Exercise 1',h:'Question',b:'<p>Exercise text…</p><p class="muted">Try it on paper, then press Next for the solution.</p>'},
  {s:2,t:'Exercise 1 · Solution',h:'Solution',b:'<p>Full solution…</p>'},
  {s:3,t:'Finish',finish:true}
];
/* Optional hooks, referenced by after:'name'. Each runs after its slide renders, with the slide object. */
var AFTER={
  player:function(s){stepPlayer(document.getElementById('player'),s.steps)}
};
/* ================================================================================ */

function stepPlayer(host,steps){
  var k=0;host.innerHTML='<div class="box" data-body></div><p class="note" data-why></p><div class="ctl"><button data-a="back">← Step back</button><button data-a="step">Step →</button><button data-a="reset">Reset</button><span class="muted" data-n></span></div>';
  var body=host.querySelector('[data-body]'),why=host.querySelector('[data-why]'),n=host.querySelector('[data-n]');
  function draw(){var h='';for(var j=0;j<=k;j++){var st=steps[j];h+='<div>'+(typeof st.show==='function'?st.show(j):st.show)+'</div>'}
    body.innerHTML=h;why.innerHTML=steps[k].why||'';n.textContent='Step '+(k+1)+' of '+steps.length;
    host.querySelector('[data-a=back]').disabled=k===0;host.querySelector('[data-a=step]').disabled=k===steps.length-1;typeset(host)}
  host.querySelector('[data-a=back]').onclick=function(){if(k>0){k--;draw()}};
  host.querySelector('[data-a=step]').onclick=function(){if(k<steps.length-1){k++;draw()}};
  host.querySelector('[data-a=reset]').onclick=function(){k=0;draw()};draw();
}
function typeset(el){try{if(window.MathJax&&MathJax.typesetPromise)MathJax.typesetPromise([el]).catch(function(){})}catch(e){}}
function esc(x){return String(x).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function plain(h){return String(h||'').replace(/<[^>]*>/g,' ')}
var store={get:function(k,d){try{var v=localStorage.getItem(LESSON.key+':'+k);return v===null?d:JSON.parse(v)}catch(e){return d}},set:function(k,v){try{localStorage.setItem(LESSON.key+':'+k,JSON.stringify(v))}catch(e){}}};

var $=function(id){return document.getElementById(id)};
var slideEl=$('slide'),side=$('side'),sheet=$('sheet'),sheetBody=$('sheetBody'),arBtn=$('arToggle');
var answers=store.get('ans',{}),seen=store.get('seen',{}),marked=store.get('marked',{}),arOn=store.get('ar',true);
var i=store.get('pos',0);if(!(i>=0&&i<S.length))i=0;
var query='',filter='all';
var checks=S.map(function(s,k){return s.q?k:-1}).filter(function(k){return k>=0});
var hasAr=S.some(function(s){return s.ar})||!!LESSON.arSummary;
$('crumb').textContent=LESSON.crumb;$('lname').textContent=LESSON.name;
arBtn.hidden=!hasAr;
function title(s){return s.q?(s.t||'Quick check'):s.finish?'Finish':(s.h||s.t)}

function outline(withChips){
  var q=query.toLowerCase(),cur=S[i].s,h='';
  h+='<label class="lbl" for="find'+(withChips?'2':'')+'">Find in this lesson</label><div class="search"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><circle cx="7" cy="7" r="4.5"/><path d="M10.5 10.5L14 14"/></svg><input id="find'+(withChips?'2':'')+'" placeholder="Search slides, terms, examples" value="'+esc(query)+'"></div>';
  if(withChips){var nUnseen=S.filter(function(s,k){return !seen[k]}).length,nM=Object.keys(marked).length;
    h+='<div class="chips">'+[['all','All'],['unseen','Not seen · '+nUnseen],['checks','Checks · '+checks.length],['marked','Marked · '+nM]].map(function(c){return '<button class="chip" data-f="'+c[0]+'" aria-pressed="'+(filter===c[0])+'">'+c[1]+'</button>'}).join('')+'</div>'}
  var any=false;
  LESSON.sections.forEach(function(name,si){
    var idx=S.map(function(s,k){return s.s===si?k:-1}).filter(function(k){return k>=0});
    var vis=idx.filter(function(k){var s=S[k];
      if(filter==='unseen'&&seen[k])return false;if(filter==='checks'&&!s.q)return false;if(filter==='marked'&&!marked[k])return false;
      return !q||(title(s)+' '+plain(s.idea)+' '+plain(s.b)+' '+plain(s.ex)+' '+(s.q||'')+' '+(s.o||[]).join(' ')).toLowerCase().indexOf(q)>=0});
    if(!vis.length)return;any=true;
    var done=idx.filter(function(k){return seen[k]}).length,open=si===cur||q||filter!=='all';
    var icon=done===idx.length?'<svg width="18" height="18" viewBox="0 0 18 18" aria-hidden="true"><circle cx="9" cy="9" r="8" fill="var(--accent-soft)"/><path d="M5.5 9.2l2.3 2.3 4.7-4.8" fill="none" stroke="var(--accent)" stroke-width="1.8"/></svg>':
      '<svg width="18" height="18" viewBox="0 0 18 18" aria-hidden="true"><circle cx="9" cy="9" r="7.5" fill="none" stroke="var(--line)" stroke-width="2"/>'+(done?'<circle cx="9" cy="9" r="7.5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-dasharray="'+(47.1*done/idx.length).toFixed(1)+' 47.1" transform="rotate(-90 9 9)"/>':'')+'</svg>';
    h+='<div class="sec'+(si===cur?' cur':'')+'"><button class="sec-h" data-go="'+idx[0]+'">'+icon+'<span>'+esc(name)+'</span><span class="c">'+done+'/'+idx.length+'</span></button>';
    if(open)vis.forEach(function(k){var s=S[k];h+='<button class="item" data-go="'+k+'" aria-current="'+(k===i)+'">'+(seen[k]&&k!==i?'<span class="seen" aria-hidden="true"></span>':'')+'<span>'+esc(plain(title(s)))+'</span>'+(s.q?'<span class="t">Check</span>':marked[k]?'<span class="t">Marked</span>':'')+'</button>'});
    h+='</div>';
  });
  if(!any)h+='<p class="empty">Nothing matches. Try another word.</p>';
  var mk=Object.keys(marked).map(Number).sort(function(a,b){return a-b});
  if(mk.length&&!withChips)h+='<div class="marked"><span class="lbl">Marked for review</span>'+mk.map(function(k){return '<button data-go="'+k+'">'+esc(plain(title(S[k])))+'</button>'}).join('')+'</div>';
  return h;
}
function bindOutline(host,isSheet){
  host.querySelectorAll('[data-go]').forEach(function(b){b.addEventListener('click',function(){if(isSheet)closeSheet();go(+b.dataset.go)})});
  host.querySelectorAll('[data-f]').forEach(function(b){b.addEventListener('click',function(){filter=b.dataset.f;drawSheet()})});
  var inp=host.querySelector('input');inp.addEventListener('input',function(){query=inp.value;var pos=inp.selectionStart;isSheet?drawSheet():drawSide();var n=host.querySelector('input');n.focus();try{n.setSelectionRange(pos,pos)}catch(e){}});
}
function drawSide(){side.innerHTML=outline(false);bindOutline(side,false)}
function drawSheet(){sheetBody.innerHTML=outline(true);bindOutline(sheetBody,true)}
function openSheet(){filter='all';drawSheet();sheet.hidden=false;document.body.style.overflow='hidden'}
function closeSheet(){sheet.hidden=true;document.body.style.overflow=''}
$('openContents').onclick=openSheet;$('closeContents').onclick=closeSheet;
arBtn.onclick=function(){arOn=!arOn;store.set('ar',arOn);render()};

function arHTML(ar){if(!ar||!arOn)return '';var h=typeof ar==='string'?'':'<span class="h">'+ar.h+'</span>';return '<div class="ar-note" lang="ar" dir="rtl">'+h+(typeof ar==='string'?ar:ar.t)+'</div>'}
function markBtn(){return '<button class="pill" id="markBtn" aria-pressed="'+!!marked[i]+'"><svg width="14" height="14" viewBox="0 0 14 14" fill="'+(marked[i]?'currentColor':'none')+'" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M3 1.5h8v11l-4-3-4 3z"/></svg>'+(marked[i]?'Marked':'Mark for review')+'</button>'}
function bindMark(){var m=$('markBtn');if(m)m.onclick=function(){if(marked[i])delete marked[i];else marked[i]=1;store.set('marked',marked);render()}}

function dotsHTML(){return '<div class="dots" aria-label="Quick checks so far">'+checks.map(function(k){var c=k in answers?(answers[k]===S[k].a?'ok':'no'):'';return '<span class="'+c+(k===i?' cur':'')+'"></span>'}).join('')+'</div>'}

function renderCheck(s){
  var n=checks.indexOf(i)+1,ans=i in answers?answers[i]:null;
  var h='<div class="slide-top"><span class="eyebrow amber">Quick check '+n+' of '+checks.length+' · '+esc(LESSON.sections[s.s])+'</span>'+dotsHTML()+'</div><div class="qwrap"><div style="display:flex;flex-direction:column;gap:16px;min-width:0"><h1>'+s.q+'</h1><div class="opts" role="group" aria-label="Answer options">';
  s.o.forEach(function(o,j){var cls=ans===null?'':j===s.a?' right':j===ans?' wrong':'';var tg=ans===null?'':j===s.a?'Correct answer':j===ans?'Your answer':'';
    h+='<button class="opt'+cls+'" data-j="'+j+'"'+(ans!==null?' disabled':'')+'><span class="let">'+'ABCDEFGH'[j]+'</span><span>'+o+'</span><span class="tg">'+tg+'</span></button>'});
  h+='</div>'+(ans===null?'<p class="muted" style="font-size:14px">Pick an answer to see the explanation.</p>':'')+'</div><aside aria-live="polite" style="display:flex;flex-direction:column;gap:12px;min-width:0">';
  if(ans===null){h+=s.hint?'<div class="hint"><span class="lbl">Hint</span><p>'+s.hint+'</p></div>':''}
  else{var ok=ans===s.a,wn=s.whyNot||{};
    h+='<div class="fb '+(ok?'ok':'no')+'"><span class="h">'+(ok?'Correct.':'Not quite. The answer is '+'ABCDEFGH'[s.a]+'.')+'</span><p>'+s.why+'</p>';
    var others=Object.keys(wn).filter(function(k){return +k!==s.a});
    if(others.length)h+='<div class="others"><span class="lbl">Why not the others</span>'+others.map(function(k){return '<span style="font-size:14px"><b>'+'ABCDEFGH'[+k]+'</b> '+wn[k]+'</span>'}).join('')+'</div>';
    h+=arHTML(s.ar)+'</div><div class="ctl"><button id="retry">Try again</button>'+markBtn()+'<button id="cont" style="margin-left:auto;background:var(--accent);color:var(--accent-ink);border-color:var(--accent)">Continue →</button></div>'}
  h+='</aside></div>';
  slideEl.innerHTML=h;
  slideEl.querySelectorAll('.opt').forEach(function(b){b.onclick=function(){answers[i]=+b.dataset.j;store.set('ans',answers);render()}});
  if($('retry'))$('retry').onclick=function(){delete answers[i];store.set('ans',answers);render()};
  if($('cont'))$('cont').onclick=function(){go(i+1)};
  bindMark();
}
function renderFinish(s){
  var got=checks.filter(function(k){return answers[k]===S[k].a}).length,tot=checks.length,C=2*Math.PI*56;
  var missed=checks.filter(function(k){return k in answers&&answers[k]!==S[k].a}),mk=Object.keys(marked).map(Number).filter(function(k){return missed.indexOf(k)<0}),items=missed.concat(mk).sort(function(a,b){return a-b});
  var h='<div style="display:flex;flex-direction:column;gap:6px"><span class="eyebrow">Lesson complete</span><h1 class="hero">'+(tot&&got===tot?'Every check correct. Well done.':'Nice work. Here\'s what to review.')+'</h1></div><div class="fin"><div style="display:flex;flex-direction:column;gap:18px;min-width:0">';
  h+='<div class="card score"><svg width="132" height="132" viewBox="0 0 132 132" role="img" aria-label="'+got+' of '+tot+' quick checks correct"><circle cx="66" cy="66" r="56" fill="none" stroke="var(--track)" stroke-width="12"/><circle cx="66" cy="66" r="56" fill="none" stroke="var(--accent)" stroke-width="12" stroke-linecap="'+(got?'round':'butt')+'" stroke-dasharray="'+(tot?C*got/tot:0).toFixed(1)+' '+C.toFixed(1)+'" transform="rotate(-90 66 66)"/><text x="66" y="76" text-anchor="middle">'+got+'/'+tot+'</text></svg><div style="display:flex;flex-direction:column;gap:8px;flex:1;min-width:200px"><span style="font-size:19px;font-weight:700">'+got+' of '+tot+' quick checks correct</span><span class="muted">'+(items.length?items.length+' item'+(items.length>1?'s':'')+' to review.':'Nothing left to review.')+'</span><div class="ctl">'+(items.length?'<button id="revAll" style="background:var(--accent);color:var(--accent-ink);border-color:var(--accent)">Review '+items.length+'</button>':'')+'<button id="restart">Start again</button></div></div></div>';
  var rows='';LESSON.sections.forEach(function(name,si){var c=checks.filter(function(k){return S[k].s===si});if(!c.length)return;var g=c.filter(function(k){return answers[k]===S[k].a}).length;
    rows+='<span>'+esc(name)+'</span><div class="b"><i class="'+(g<c.length?'mid':'')+'" style="width:'+(100*g/c.length)+'%"></i></div><span class="mono muted" style="font-size:13px">'+g+'/'+c.length+'</span>'});
  if(rows)h+='<div class="card"><span class="lbl">By section</span><div class="mast">'+rows+'</div></div>';
  h+='</div><div style="display:flex;flex-direction:column;gap:18px;min-width:0">';
  if(items.length)h+='<div class="card rev"><span class="lbl">Review before the quiz</span>'+items.map(function(k){var s=S[k];return '<button data-go="'+k+'"><span style="font-weight:600">'+(s.q||plain(title(s)))+'</span>'+(s.q&&k in answers&&answers[k]!==s.a?'<span class="muted" style="font-size:14px">You chose '+s.o[answers[k]]+'. Answer: <b style="color:var(--accent)">'+s.o[s.a]+'</b></span>':'<span style="font-size:13px;color:var(--amber-ink)">Marked</span>')+'</button>'}).join('')+'</div>';
  h+='<div class="card"><span class="lbl">Key points</span><ul>'+LESSON.keyPoints.map(function(p){return '<li>'+p+'</li>'}).join('')+'</ul>'+(LESSON.arSummary&&arOn?'<div class="ar-note" lang="ar" dir="rtl">'+LESSON.arSummary+'</div>':'')+(LESSON.reading?'<span class="muted" style="font-size:14px">Read: '+LESSON.reading+'</span>':'')+'</div></div></div>';
  slideEl.innerHTML=h;
  slideEl.querySelectorAll('[data-go]').forEach(function(b){b.onclick=function(){go(+b.dataset.go)}});
  if($('revAll'))$('revAll').onclick=function(){go(items[0])};
  $('restart').onclick=function(){answers={};seen={};store.set('ans',{});store.set('seen',{});go(0)};
}
function renderSlide(s){
  var dg='';if(s.dg){var t=document.getElementById('dg-'+s.dg);if(t)dg=t.innerHTML}
  var h='<div class="slide-top"><span class="eyebrow">'+(s.t||'')+'</span>'+(s.hero?'':markBtn())+'</div><h1'+(s.hero?' class="hero"':'')+'>'+(s.h||'')+'</h1>';
  if(s.idea||s.ar)h+='<section class="card" aria-label="Concept">'+(s.hero?'':'<span class="lbl">The idea</span>')+'<div class="body">'+(s.idea||'')+'</div>'+arHTML(s.ar)+'</section>';
  if(s.b||dg)h+=(s.b||'')+dg;
  if(s.ex)h+='<section class="card ex-card" aria-label="Example"><span class="lbl">Example</span><div class="body" style="font-size:16px">'+s.ex+'</div></section>';
  slideEl.innerHTML=h;bindMark();
  if(s.after&&AFTER[s.after])AFTER[s.after](s);
}
function render(){
  var s=S[i];seen[i]=1;store.set('seen',seen);store.set('pos',i);
  slideEl.className='slide anim';
  if(s.q)renderCheck(s);else if(s.finish)renderFinish(s);else renderSlide(s);
  typeset(slideEl);
  arBtn.setAttribute('aria-pressed',arOn);
  $('pbar').style.width=(100*(i+1)/S.length)+'%';$('pnum').textContent=(i+1)+' / '+S.length;
  $('prev').disabled=i===0;$('next').disabled=i===S.length-1;$('next').textContent=i===S.length-2?'Finish →':'Next →';
  $('nextName').textContent=i<S.length-1?'Next: '+plain(title(S[i+1])):'';
  drawSide();if(!sheet.hidden)drawSheet();
  var cur=side.querySelector('[aria-current="true"]');if(cur&&cur.scrollIntoView)cur.scrollIntoView({block:'nearest'});
}
function go(k){if(k<0||k>=S.length)return;i=k;render();window.scrollTo({top:0})}
$('prev').onclick=function(){go(i-1)};$('next').onclick=function(){go(i+1)};
document.addEventListener('keydown',function(e){var t=e.target.tagName;if(t==='INPUT'||t==='TEXTAREA'||t==='SELECT')return;
  if(e.key==='Escape'&&!sheet.hidden)closeSheet();if(e.key==='ArrowRight')go(i+1);if(e.key==='ArrowLeft')go(i-1)});
render();
if(window.MathJax&&MathJax.startup&&MathJax.startup.promise)MathJax.startup.promise.then(function(){typeset(slideEl)});
})();
</script>
```
