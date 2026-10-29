---
name: blog-review
description: Review a technical blog post draft (.qmd, .md, .ipynb) against the house style of prteek's Hugging Face posts — structure, tone, clarity and depth — and make specific, line-referenced suggestions. Use when asked to review, critique or give feedback on a blog post or write-up, or when invoked on a blog file. Reviews only; does not rewrite the file unless asked.
---

# Blog review

Review a draft against the style of the published posts (user-journey Markov chain, ratings beta-binomial, sparse-panel PyTorch, rentership mixed models). The target: a reader who knows some statistics/ML gets the question, the method, the result and its limits, with as much depth as the claim needs and no more.

## How to run

1. Read the file named in `$ARGUMENTS` (or the blog file the user points to). For `.qmd`, judge the prose and the output it produces; ignore setup code cells. If a rendered `.md` sits next to it, read that too: inline `{python}` values only show there.
2. Score each aspect below: **good**, **needs work** or **missing**. Skip aspects the draft hasn't reached yet and say so; don't review a stub as if it were finished.
3. For every problem, give the location (`file:line` or the section heading), quote the text, say which rule it breaks, and give a concrete rewrite in the house voice. One suggested sentence beats a paragraph of advice.
4. End with the **top 3 changes** that would improve the post most, in priority order.
5. Don't edit the file unless the user asks. Typos and grammar go in one short list at the end, not mixed into the style review.

## Structure

- **Title** is a question or plain claim ("How Well Does a Markov Chain Predict Active Users?"); **subtitle** names the method and the test ("Testing a … Model on Six Months of Held-Out Data").
- **Opening** is a concrete case or question, not background or personal story ("Two pairs of headphones: one averages 3.61 stars, the other 3.87. Is the second one actually liked more?").
- **One paragraph** says what this post builds and tests, then "Everything is open:" with 🎮 Try it (Space), 📊 Data, 💻 Code links.
- **TL;DR** of about three bullets: the method, the headline number, and the catch or limit.
- **Arc:** problem → data → simple baseline → model → test → what it says → what went wrong / limits → Lessons learned → Reproduce it / Try it → References. A model with nothing to beat (moving average, bootstrap of the mean, GLM without the key term) is a gap.
- **Headings** are plain nouns or short claims ("The data", "Each user has a preference", "A bias to fix"), not clever or vague.
- **Lessons learned:** bold imperative + one sentence of evidence from this post ("**Report the interval, not just the estimate.** A point estimate of 1.35 … sounds like a win; the interval says …"). They are reusable rules, not a recap.
- **Ending:** a short runnable snippet (5–8 lines) plus the Space link, then references in author–year form.

## Tone

- Impersonal, present tense; "we" sparingly, "I" rarely. No "I recently came across", "In this post I will try to".
- No hype words: amazing, powerful, novel, game-changing, simply, just, obviously. Numbers carry the weight.
- Short declarative sentences. Dry one-line verdicts are welcome ("It reads sensibly." "It didn't, quite.").
- Limits stated flatly and early, not hedged ("That is expected for a model this simple. It knows nothing about …"). Flag both overclaiming and vague hedging ("may", "could potentially", "it seems").
- British spelling where the existing posts use it (modelling, favourable, parameterise).

## Clarity

- **Every number is interpreted:** units, scale and what it means ("0.15 ≈ 15%", "1.49 times the odds", "55% came back on their second day, against 47% before"). Flag raw coefficients, unexplained metrics, too many decimal places.
- **Every table and figure gets a sentence** saying what to see in it. Figures have a caption that names what each colour or mark is.
- **One concrete row before the aggregate:** show one user, one station, one product before the matrix or the average.
- **Terms defined at first use**, in plain words, before the symbol.
- Paragraphs carry one idea; long sentences with several clauses get split.

## Depth (and no more)

- **Maths only where it defines the thing:** one equation per concept, then back to words. No derivations; link background (e.g. the likelihood primer) instead.
- **Code is 2–6 lines showing the clever bit** (the window function, the closed form, the loop). Flag plumbing, imports, plotting code and long blocks.
- **Surprises get a named mechanism** ("Jensen's inequality", "part of the occupation effect is an age effect"), then stop.
- **Explanations are checked once:** if the post claims a cause, it should test it with one re-run or comparison ("with the test period's own matrix, the MAU error falls from 5.6% to 1.9%").
- **Flag both directions:** sections that wander into tangents, side experiments or exhaustive tuning (cut or move to the repo), and claims that are asserted without a number or test (add one).
- Rough size: 1,700–2,800 words of rendered prose. Well outside that is worth a comment, not a rule.

## Output format

```
## Verdict
<two or three sentences: what works, the biggest gap>

## Structure | Tone | Clarity | Depth
<per aspect: rating, then bullets>
- `index.qmd:34` "I recently came across the amazing idea…" — personal, hype word, no concrete case.
  → "Ask an LLM for 1 + 1 and it doesn't add; it recalls."

## Top 3 changes
1. …

## Typos and grammar
- `index.qmd:36` computaion → computation
```
