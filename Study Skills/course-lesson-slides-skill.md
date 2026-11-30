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

1. Copy the template below into the scratchpad as a new file (e.g. `ics202-heaps.html`). Edit only the `LESSON`, `S` and `AFTER` block, plus optional `<template id="dg-…">` diagrams. The engine already handles navigation, the progress bar, saved position, quick checks, the finish slide, light/dark mode and phone layout.
2. Set `<title>` to a short name such as `ICS 202 Heaps` and `LESSON.key` to a unique id, so two lessons don't share saved progress.
3. **Slides:**
   - One idea per slide, with a short title and little text. A typical chapter is 25–45 slides.
   - Make `sections` mirror the material's main parts.
   - Put a **quick check** (`q`, `o`, `a`, `why`) every 3–6 slides, in the style of the user's real exams: scenarios, "BEST/MOST" wording, plausible distractors, and tracing or computing questions.
   - Present each **exercise** as a question slide, followed by a separate solution slide.
   - Fill `keyPoints` and `reading`. The finish slide shows the score, the missed questions and the key points automatically.
4. **Interactivity:** use `stepPlayer(host, steps)` for worked examples, proofs, algorithm traces and code traces. A step's `show` can be a function, so it can draw an SVG of the array or tree at that step. Put custom tools in `AFTER` hooks.
   - In SVG, use the classes `bx`, `ln`, `hl` and `lbl`, so colors follow the theme. Never hard-code colors.
5. **Math:** keep the two MathJax lines in the head, and delete them for non-math courses.
   - Write `\\( … \\)` inline and `\\[ … \\]` display. Backslashes double inside JS strings (`\\frac`, `\\sum`).
   - Escape apostrophes inside single-quoted strings (`don\'t`).
6. **Test once** with Playwright (it is preinstalled):
   - Block external requests with `page.route(/^https/, r => r.abort())`.
   - Click through every slide at 390px and 1100px width.
   - Confirm there are no `pageerror` events and `document.documentElement.scrollWidth` equals the viewport width.
   - Take one screenshot to look at.
7. **Publish** with the Artifact tool (icon `book`). To update or redesign later, republish the **same file path**, so the user's link keeps working.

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
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&family=JetBrains+Mono:wght@400;500&family=Schibsted+Grotesk:wght@600;700;800&display=swap">
<!-- MATH ONLY: keep this line for math courses, delete it otherwise -->
<script>window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']]},svg:{fontCache:'global'},startup:{typeset:false}};</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg-full.js"></script>
<style>
:root{
  --canvas:#e9ebef; --dot:#cdd1d8; --frame:#ffffff; --sunk:#f4f5f8; --ink:#14161c; --muted:#5a6070; --line:#d5d9e1;
  --accent:#3d3fb8; --accent-soft:#e6e6fb; --coral:#c2492f; --coral-soft:#fbe6e0;
  --good:#23794a; --good-soft:#dcf0e4; --bad:#b3382a; --bad-soft:#f8dfda;
  --f-display:"Schibsted Grotesk","Segoe UI",system-ui,sans-serif;
  --f-body:"Atkinson Hyperlegible","Segoe UI",system-ui,sans-serif;
  --f-mono:"JetBrains Mono",ui-monospace,Menlo,Consolas,monospace;
}
@media (prefers-color-scheme: dark){ :root:not([data-theme="light"]){
  --canvas:#111318; --dot:#262a33; --frame:#191c23; --sunk:#20242c; --ink:#e8eaf0; --muted:#9aa1b0; --line:#2e333d;
  --accent:#9b9df5; --accent-soft:#272a52; --coral:#f08d74; --coral-soft:#3e2620;
  --good:#6cd19b; --good-soft:#173826; --bad:#f08b7c; --bad-soft:#3d1f1a; color-scheme:dark }}
:root[data-theme="dark"]{
  --canvas:#111318; --dot:#262a33; --frame:#191c23; --sunk:#20242c; --ink:#e8eaf0; --muted:#9aa1b0; --line:#2e333d;
  --accent:#9b9df5; --accent-soft:#272a52; --coral:#f08d74; --coral-soft:#3e2620;
  --good:#6cd19b; --good-soft:#173826; --bad:#f08b7c; --bad-soft:#3d1f1a; color-scheme:dark }
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;background-color:var(--canvas);background-image:radial-gradient(var(--dot) 1px,transparent 1.2px);background-size:22px 22px;color:var(--ink);font:18px/1.62 var(--f-body);
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.wrap{max-width:860px;margin:0 auto;padding-block:24px 120px;display:grid;gap:18px}
h1,h2,h3{font-family:var(--f-display);line-height:1.12;text-wrap:balance;margin:0;letter-spacing:-.015em}
h1{font-size:clamp(34px,7vw,56px);font-weight:800} h2{font-size:clamp(25px,4.6vw,32px);font-weight:800} h3{font-size:18px;font-weight:700}
p{margin:0} ul,ol{margin:0;padding-left:22px} li+li{margin-top:6px} b{font-weight:700} .muted{color:var(--muted)}
button{font:inherit;color:inherit} button:focus-visible,select:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
code{font-family:var(--f-mono);font-size:.86em;background:var(--sunk);padding:1px 5px;border-radius:4px}
pre.code{margin:0;font:14px/1.6 var(--f-mono);background:var(--sunk);border:1px solid var(--line);border-radius:8px;padding:12px 14px;overflow-x:auto}
pre.code .hl{display:block;background:var(--accent-soft);margin:0 -14px;padding:0 14px;border-left:3px solid var(--accent)}
.eyebrow{font:500 12px/1.4 var(--f-mono);letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.top select{font:600 14px var(--f-body);padding:7px 10px;border-radius:999px;border:1px solid var(--line);background:var(--frame);color:var(--ink);max-width:100%}
.track{display:grid;grid-template-columns:repeat(var(--n),1fr);gap:4px}
.track button{border:0;padding:0;background:none;cursor:pointer;display:grid;gap:5px;text-align:left;min-width:0}
.track .fill{height:6px;border-radius:3px;background:var(--line);overflow:hidden}
.track .fill i{display:block;height:100%;width:0;background:var(--accent);transition:width .3s}
.track .nm{font:500 11px var(--f-mono);color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.track button.cur .nm{color:var(--accent)}
@media (max-width:560px){.track .nm{display:none}}
.slide{background:var(--frame);border:1px solid var(--line);border-radius:10px;padding:clamp(22px,4vw,40px);display:grid;gap:18px;align-content:start;min-height:440px;min-width:0}
.slide.check{border-top:5px solid var(--coral)}
.slide .tag{font:500 12px var(--f-mono);letter-spacing:.06em;text-transform:uppercase;color:var(--accent)}
.slide.check .tag{color:var(--coral)}
.slide.anim{animation:in .28s ease-out} @keyframes in{from{opacity:.4;transform:translateY(8px)}to{opacity:1;transform:none}}
.def{background:var(--accent-soft);border-radius:8px;padding:14px 16px}
.grid2,.grid3{display:grid;gap:12px} .grid2{grid-template-columns:repeat(2,minmax(0,1fr))} .grid3{grid-template-columns:repeat(3,minmax(0,1fr))}
@media (max-width:620px){.grid2,.grid3{grid-template-columns:1fr}}
.box{background:var(--sunk);border-radius:8px;padding:14px 16px;display:grid;gap:6px;min-width:0}
.box .k,.ex .k{font:500 12px var(--f-mono);letter-spacing:.05em;text-transform:uppercase;color:var(--accent)}
.ex{border-left:3px solid var(--coral);padding:4px 0 4px 14px;display:grid;gap:4px} .ex .k{color:var(--coral)}
.big{font:800 64px/1 var(--f-display);color:var(--accent);font-variant-numeric:tabular-nums}
.chips{display:flex;flex-wrap:wrap;gap:6px} .chip{font:500 13px var(--f-mono);padding:4px 10px;border-radius:6px;background:var(--accent-soft);color:var(--accent)}
.tbl{overflow-x:auto;border:1px solid var(--line);border-radius:8px}
table{border-collapse:collapse;width:100%;font-size:15.5px} th,td{text-align:left;padding:10px 12px;border-bottom:1px solid var(--line);vertical-align:top}
th{font:500 11.5px var(--f-mono);letter-spacing:.05em;text-transform:uppercase;color:var(--muted);background:var(--sunk)} tr:last-child td{border-bottom:0}
.steps{display:grid;gap:10px;counter-reset:s} .steps>div{display:grid;grid-template-columns:34px minmax(0,1fr);gap:12px;align-items:start}
.steps>div::before{counter-increment:s;content:counter(s);width:30px;height:30px;border-radius:50%;background:var(--ink);color:var(--frame);display:grid;place-items:center;font:700 14px var(--f-display)}
.seg,.ctl{display:flex;flex-wrap:wrap;gap:6px;align-items:center}
.seg button,.ctl button{font:600 15px var(--f-body);border:1px solid var(--line);background:var(--frame);border-radius:999px;padding:7px 15px;cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--ink);color:var(--frame);border-color:var(--ink)}
.ctl button:disabled{opacity:.35;cursor:default}
.note{font-size:16px;background:var(--sunk);border-radius:8px;padding:10px 14px;min-height:46px}
.dg{overflow-x:auto;background:var(--frame);border:1px solid var(--line);border-radius:8px;padding:10px}
.dg svg{display:block;width:100%;height:auto;min-width:300px;max-width:680px;margin-inline:auto}
svg text{font-family:var(--f-body);fill:var(--ink);font-size:14px} svg .bx{fill:var(--frame);stroke:var(--ink);stroke-width:1.3}
svg .ln{stroke:var(--ink);stroke-width:1.3;fill:none} svg .hl{fill:var(--accent-soft);stroke:var(--accent);stroke-width:2.2} svg .lbl{fill:var(--accent);font-size:13px}
input.in{font:16px var(--f-mono);padding:8px 10px;border:1px solid var(--line);border-radius:6px;background:var(--sunk);color:var(--ink);min-width:0;width:100%}
.opts{display:grid;gap:8px}
.opts button{text-align:left;background:var(--sunk);border:1px solid var(--line);border-radius:8px;padding:11px 14px;cursor:pointer;font-size:17px}
.opts button:hover:not(:disabled){border-color:var(--accent)} .opts button.right{background:var(--good-soft);border-color:var(--good)}
.opts button.wrong{background:var(--bad-soft);border-color:var(--bad)} .opts button:disabled{cursor:default}
.fb{font-size:16px;padding:10px 14px;border-radius:8px} .fb.ok{background:var(--good-soft)} .fb.no{background:var(--bad-soft)}
.result{display:flex;align-items:center;gap:18px;flex-wrap:wrap}
.bar{position:fixed;left:0;right:0;bottom:0;z-index:8;background:var(--frame);border-top:1px solid var(--line);
  padding:10px max(16px,env(safe-area-inset-right,0px)) calc(10px + env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px))}
.bar .in{max-width:860px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;gap:12px}
.count{font:500 14px var(--f-mono);color:var(--muted);text-align:center} .count .hint{display:block;font-size:11px}
@media (max-width:560px){.count .hint{display:none}}
.btn{font:700 16px var(--f-body);border:1px solid var(--line);background:var(--frame);border-radius:999px;padding:10px 20px;cursor:pointer;min-width:104px}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--frame)} .btn:disabled{opacity:.35;cursor:default}
@media (prefers-reduced-motion:reduce){.slide.anim{animation:none}*{transition:none!important}}
</style>

<div class="wrap">
  <div class="top"><span class="eyebrow" id="crumb"></span><select id="jump" aria-label="Jump to section"></select></div>
  <div class="track" id="track"></div>
  <article class="slide" id="slide" aria-live="polite"></article>
</div>
<div class="bar"><div class="in">
  <button class="btn" id="prev">← Back</button><div class="count" id="count"></div><button class="btn primary" id="next">Next →</button>
</div></div>

<!-- Optional static diagrams: <template id="dg-NAME"><div class="dg"><svg viewBox="...">…</svg></div></template>, used in a slide as {dg:'NAME'} -->

<script>
(function(){
'use strict';
/* ===================== LESSON CONTENT: edit only this block ===================== */
var LESSON={
  key:'course-lesson-id',                       // unique per lesson (localStorage namespace)
  crumb:'COURSE 000 · Lecture N · Topic',
  sections:['Start','Part A','Part B','Finish'],
  keyPoints:['First key point','Second key point'],
  reading:'Textbook, Chapter N'
};
var S=[
  {s:0,t:'Lecture N',h:'',b:'<h1>Lesson title</h1><p class="muted">Next / Back or the ← → keys. Coral slides are quick checks.</p>'},
  {s:1,t:'Part A',h:'A concept',b:'<p class="def"><b>Term</b> is …</p><ul><li>Point</li></ul><div class="ex"><span class="k">Example</span><p>…</p></div>'},
  {s:1,t:'Part A',h:'Step-through example',b:'<div id="player"></div>',after:'player',
    steps:[{show:'Line 1 of the working',why:'Why we do it'},{show:'Line 2',why:'Why'}]},
  {s:1,t:'Quick check',q:'Question text?',o:['A','B','C','D'],a:1,why:'Reason the answer is right.'},
  {s:2,t:'Exercise 1',h:'Question',b:'<p>Exercise text…</p><p class="muted">Try it, then press Next for the solution.</p>'},
  {s:2,t:'Exercise 1 · Solution',h:'Solution',b:'<p>Full solution…</p>'},
  {s:3,t:'Finish',b:'FINISH'}
];
/* Optional per-slide hooks, referenced by after:'name'. Each runs after the slide renders. */
var AFTER={
  player:function(s){stepPlayer(document.getElementById('player'),s.steps)}
};
/* ================================================================================ */

/* Generic Step / Back / Reset player: steps = [{show:'html', why:'html'}] (show may be a function(i) returning html) */
function stepPlayer(host,steps){
  var k=0;host.innerHTML='<div class="box" data-body></div><p class="note" data-why></p><div class="ctl"><button data-a="back">← Step back</button><button data-a="step">Step →</button><button data-a="reset">Reset</button><span class="muted" data-n></span></div>';
  var body=host.querySelector('[data-body]'),why=host.querySelector('[data-why]'),n=host.querySelector('[data-n]');
  function draw(){var html='';for(var j=0;j<=k;j++){var st=steps[j];html+='<div>'+(typeof st.show==='function'?st.show(j):st.show)+'</div>'}
    body.innerHTML=html;why.innerHTML=steps[k].why||'';n.textContent='Step '+(k+1)+' of '+steps.length;
    host.querySelector('[data-a=back]').disabled=k===0;host.querySelector('[data-a=step]').disabled=k===steps.length-1;typeset(host)}
  host.querySelector('[data-a=back]').onclick=function(){if(k>0){k--;draw()}};
  host.querySelector('[data-a=step]').onclick=function(){if(k<steps.length-1){k++;draw()}};
  host.querySelector('[data-a=reset]').onclick=function(){k=0;draw()};draw();
}
function typeset(el){try{if(window.MathJax&&MathJax.typesetPromise)MathJax.typesetPromise([el]).catch(function(){})}catch(e){}}
var store={get:function(k){try{return localStorage.getItem(LESSON.key+k)}catch(e){return null}},set:function(k,v){try{localStorage.setItem(LESSON.key+k,v)}catch(e){}}};

var slideEl=document.getElementById('slide'),prev=document.getElementById('prev'),next=document.getElementById('next'),count=document.getElementById('count'),track=document.getElementById('track'),jump=document.getElementById('jump');
document.getElementById('crumb').textContent=LESSON.crumb;
var answers={};try{answers=JSON.parse(store.get('ans')||'{}')||{}}catch(e){answers={}}
var i=parseInt(store.get('pos')||'0',10);if(!(i>=0&&i<S.length))i=0;
var checks=S.map(function(s,k){return s.q?k:-1}).filter(function(k){return k>=0});
track.style.setProperty('--n',LESSON.sections.length);
LESSON.sections.forEach(function(name,si){
  var b=document.createElement('button');b.innerHTML='<span class="fill"><i></i></span><span class="nm">'+name+'</span>';b.setAttribute('aria-label','Go to '+name);
  b.addEventListener('click',function(){go(S.findIndex(function(s){return s.s===si}))});track.appendChild(b);
  var o=document.createElement('option');o.value=si;o.textContent=(si?si+'. ':'')+name;jump.appendChild(o);
});
jump.addEventListener('change',function(){go(S.findIndex(function(s){return s.s===+jump.value}))});
function finishHTML(){
  var got=checks.filter(function(k){return answers[k]===S[k].a}).length,done=checks.filter(function(k){return k in answers}).length;
  var miss=checks.filter(function(k){return k in answers&&answers[k]!==S[k].a});
  return '<h2>Lesson complete</h2><div class="result"><span class="big">'+got+' / '+checks.length+'</span><p class="muted">quick checks correct'+(done<checks.length?' ('+(checks.length-done)+' skipped)':'')+'</p></div>'+
   (miss.length?'<div class="box"><span class="k">Review these</span><ul>'+miss.map(function(k){return '<li>'+S[k].q+' <span class="muted">→ '+S[k].o[S[k].a]+'</span></li>'}).join('')+'</ul></div>':'')+
   '<div class="box"><span class="k">Key points</span><ul>'+LESSON.keyPoints.map(function(p){return '<li>'+p+'</li>'}).join('')+'</ul></div>'+
   (LESSON.reading?'<p class="muted">Read: '+LESSON.reading+'</p>':'')+'<div><button class="btn" id="restart">Start again</button></div>';
}
function render(){
  var s=S[i];slideEl.className='slide anim'+(s.q?' check':'');
  if(s.q){
    slideEl.innerHTML='<span class="tag">'+s.t+'</span><h2>'+s.q+'</h2><div class="opts">'+s.o.map(function(o,j){return '<button data-j="'+j+'">'+o+'</button>'}).join('')+'</div><p class="fb" hidden></p>';
    var btns=slideEl.querySelectorAll('.opts button'),fb=slideEl.querySelector('.fb');
    var show=function(j){btns.forEach(function(b){b.disabled=true});btns[s.a].classList.add('right');if(j!==s.a)btns[j].classList.add('wrong');fb.hidden=false;fb.className='fb '+(j===s.a?'ok':'no');fb.innerHTML=(j===s.a?'Correct. ':'Not quite. ')+s.why;typeset(fb)};
    btns.forEach(function(b){b.addEventListener('click',function(){var j=+b.dataset.j;answers[i]=j;store.set('ans',JSON.stringify(answers));show(j)})});
    if(i in answers)show(answers[i]);
  }else if(s.b==='FINISH'){
    slideEl.innerHTML='<span class="tag">'+s.t+'</span>'+finishHTML();
    document.getElementById('restart').addEventListener('click',function(){answers={};store.set('ans','{}');go(0)});
  }else{
    var dg='';if(s.dg){var t=document.getElementById('dg-'+s.dg);if(t)dg=t.innerHTML}
    slideEl.innerHTML='<span class="tag">'+s.t+'</span>'+(s.h?'<h2>'+s.h+'</h2>':'')+(s.dgFirst?dg+s.b:s.b+dg);
    if(s.after&&AFTER[s.after])AFTER[s.after](s);
  }
  typeset(slideEl);
  prev.disabled=i===0;next.disabled=i===S.length-1;next.textContent=i===S.length-2?'Finish →':'Next →';
  count.innerHTML=(i+1)+' / '+S.length+'<span class="hint">← → keys</span>';jump.value=s.s;
  [].forEach.call(track.children,function(b,si){
    var idx=S.map(function(x,k){return x.s===si?k:-1}).filter(function(k){return k>=0});if(!idx.length)return;
    var first=idx[0],last=idx[idx.length-1],pct=i>last?100:i<first?0:((i-first+1)/idx.length*100);
    b.querySelector('i').style.width=pct+'%';b.classList.toggle('cur',si===s.s);
  });
  store.set('pos',i);
}
function go(k){if(k<0||k>=S.length)return;i=k;render();window.scrollTo({top:0})}
prev.addEventListener('click',function(){go(i-1)});next.addEventListener('click',function(){go(i+1)});
document.addEventListener('keydown',function(e){var t=e.target.tagName;if(t==='SELECT'||t==='INPUT'||t==='TEXTAREA')return;if(e.key==='ArrowRight')go(i+1);if(e.key==='ArrowLeft')go(i-1)});
render();
if(window.MathJax&&MathJax.startup&&MathJax.startup.promise)MathJax.startup.promise.then(function(){typeset(slideEl)});
})();
</script>
```
