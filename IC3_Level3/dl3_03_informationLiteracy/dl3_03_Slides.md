---
marp: true
theme: default
class: invert
paginate: true
---

# Lesson 03: Information Literacy
## Presentation Slides
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

# Lesson 03: Information Literacy
### From "I can find it" to "I can prove it's true"

**Domain 3 — Information Literacy (Level 3 / Evaluation)**

- 3.1 Construct an effective information search
- 3.2 Evaluate digital information sources and multiple search results

*Level 1 was "know the terms." Level 2 was "apply them." Level 3 is the top tier: you **construct** a precise query from scratch and you **judge** competing sources against each other. This is the level employers actually pay for.*

---

## Sub-Lesson 03a: Construct an Effective Information Search

# What "construct" really means

Anyone can type words into a box. **Constructing** a search means you engineer the query on purpose so it returns *only* what you need — no firehose, no noise.

At Level 3 you're expected to:

- Combine **Boolean operators** (AND, OR, NOT) correctly
- **Nest** operators with parentheses to control the logic
- Pick the **right search engine** for the *type* of information (text, image, audio, connected device)

If a query returns junk, that's not the internet's fault — it's a construction error you can fix.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Boolean AND — narrows results

**AND** requires that **both** terms appear on the page. Every AND you add makes the result set **smaller and more specific**.

```
"project manager" AND SQL
```

Only pages that mention *both* "project manager" **and** SQL survive.

**Exam rule:** *To narrow results, combine search terms using the AND operator.* → **Yes.**

Think of AND as a filter that keeps stacking conditions — each one throws more pages out.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Boolean OR — broadens results

**OR** accepts **either** term (or both). Every OR you add makes the result set **larger**.

```
horses OR cows OR pigs OR sheep
```

Returns any page containing **any one** of those words — not pages that must contain all four.

**Exam rule:** *To broaden search results, combine alternative search terms using the OR operator.* → **Yes.**

Use OR for synonyms and alternatives: `laptop OR notebook OR ultrabook`.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Boolean NOT — narrows (it does NOT broaden!)

This is the trap the exam loves. **NOT excludes** a term — which makes results **fewer and narrower**, not broader.

```
"project manager" AND NOT Spanish
```

Removes every page mentioning "Spanish."

**Exam rule:** *To broaden results, exclude words using the NOT operator.* → **No.** The NOT operator **doesn't broaden** results — **it narrows** them.

> Memorize: **AND narrows. OR broadens. NOT narrows.** Only OR makes a search bigger.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# The Boolean operators at a glance

| Operator | Effect on results | Requires / Excludes | Example |
|---|---|---|---|
| **AND** | **Narrows** | both terms must appear | `manager AND SQL` |
| **OR** | **Broadens** | either term may appear | `SQL OR Python` |
| **NOT** | **Narrows** | excludes the next term | `NOT Spanish` |

Two of three operators make your search **smaller**. Only **OR** grows it.

*NOT in Google is often typed as a minus sign: `-Spanish`. On the IC3 exam it is written as the word `NOT`.*

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Nesting: grouping logic with parentheses

When a query mixes operators, **parentheses** control what gets evaluated together — exactly like math. This is called **nesting**.

```
"project manager" AND (SQL OR Python) AND NOT Spanish
```

- `(SQL OR Python)` is solved **first** as one unit — "either database skill."
- Then `AND` requires "project manager" **and** that unit.
- Then `NOT Spanish` throws out the Spanish jobs.

Without the parentheses, the engine can misread which terms the OR belongs to. **Nesting removes the ambiguity.**

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Reading a nested query like a sentence

Evaluate the **inside of the parentheses first**, then work outward:

```
(laptop OR notebook) AND "16GB" AND NOT refurbished
```

1. `(laptop OR notebook)` → either word counts
2. `AND "16GB"` → must also say 16GB
3. `AND NOT refurbished` → drop refurbished listings

**Level 3 skill:** given a scenario, *build* the nested query; given a nested query, *predict* the results. Both appear on the exam.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Worked example: the job-database search

**Scenario:** You search a job site for **"project manager"** roles that use **SQL**, but you **don't speak Spanish**. Plain keywords returned Spanish-language jobs and non-SQL noise.

Which query returns project-manager + SQL, but **not** Spanish?

- `"Project Manager" AND SQL AND Spanish` ✗ (forces Spanish in)
- `"Project Manager" AND NOT SQL AND Spanish` ✗ (drops SQL, keeps Spanish)
- `"Project Manager" AND NOT (SQL OR Spanish)` ✗ (drops SQL too!)
- **`"Project Manager" AND SQL AND NOT Spanish`** ✓

> The right answer **requires** SQL and **excludes** Spanish. Read every AND/NOT before you choose.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Step 1 of a good search: pick the right engine

Boolean logic only helps if you're in the **right tool**. A text search engine can't identify a song, and Google can't see a webcam that isn't linked to a public page.

Before you build the query, ask: *what TYPE of thing am I searching for?*

- **Words / websites** → Google (or Bing)
- **An image's origin** → TinEye (reverse image)
- **A connected device / server** → Shodan
- **A sound / song / clip** → Shazam

Choosing the wrong engine guarantees a bad result no matter how clever your Boolean is.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# TinEye — reverse image search

**TinEye** searches by **image instead of words**. You upload a picture (or paste its URL) and TinEye reports the **first appearance and subsequent appearances** of that image online, with dates.

Use it to answer:

- Where did this photo come from?
- How old is it *really*?
- Has it been reused on other stories?

**Exam:** *TinEye can report the first appearance of an image online.* → **Yes.** If a "breaking today" photo actually surfaced five years ago, TinEye catches it in seconds.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Shodan — the search engine for devices

**Shodan** is the world's leading **IoT (Internet of Things) search engine**. Instead of web pages, it indexes **internet-connected devices**: smart TVs, webcams, routers, refrigerators, industrial controls — even power plants.

Security researchers use Shodan to find exposed devices Google can't reference.

**Exam:** *Shodan allows you to search SmartTV, power plants, fridges — any sort of IoT device connected to the internet.* → **Yes.**

> Google indexes **pages**. Shodan indexes **devices**. Different question → different engine.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Shazam — identify audio from a sample

**Shazam** listens through your device's **microphone** to a short sample and identifies **music, movies, advertising, and television shows**.

You hear a song in a store, tap Shazam, and it names the title and artist from a few seconds of audio.

**Exam:** *Shazam can identify the title of a song.* → **Yes.** It matches a short audio clip against a huge fingerprint database.

Use Shazam when your "search term" is a **sound**, not a word.

---

## Sub-Lesson 03a: Construct an Effective Information Search

# Match the need to the engine

| You need to find... | Use this engine | Why |
|---|---|---|
| Websites matching keywords | **Google** | lists page locations by keyword |
| Where/when an image appeared | **TinEye** | reverse image search + dates |
| An internet-connected device | **Shodan** | indexes IoT devices, not pages |
| A song / clip from audio | **Shazam** | matches a mic sample to a database |

**Trap:** *Google verifies fake or misleading news* → **No.** Google only **lists websites matching keywords** — it does **not** judge truth. Verifying truth is a job for fact-check tools, not the search box.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# Evaluating one result vs. comparing many

Level 3 splits into two evaluation jobs:

1. **Judge a single source** — is *this* article/image/notice credible and what does it actually say?
2. **Compare multiple results** — when three sources disagree, which do you trust, and why?

A search engine hands you a **ranked list**, not a verdict. Ranking is based on keywords and popularity — **never** on truth. The evaluation is **your** job.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# The search engine does not fact-check

Repeat until it's automatic: **Google lists websites that match your keywords. It does not verify them.**

- A top result can be false.
- A trending result can be false.
- A confident, well-designed page can be false.

Popularity, ranking, and polish are **not** evidence. To actually check a claim you compare independent sources and use dedicated fact-check tools — the search engine only *finds* candidates for you to evaluate.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# What makes a source credible

When you evaluate a single source, look for:

- **Author & expertise** — a named author with real qualifications
- **References** — sources you can find and access
- **Purpose / labeling** — is it news, opinion, analysis, or an ad?
- **Currency** — recent enough for your need
- **Corroboration** — a second independent source agrees

**Never** credibility: how many likes, shares, or how fast it's trending. *Trending ≠ true.* Share count measures attention, not accuracy.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# Validating perspective (bias)

Almost every source **leans**. Recognizing the lean is part of evaluation.

- **Left-wing bias** favors *social equality, liberalism, and revolutionary ideas.* → a **True** description
- **Right-wing bias** favors *free enterprise, private ownership, and socially conservative ideas.* → a **True** description

Two exam-tested **False** statements:

- *All stories published on the Internet have a neutral perspective.* → **False** — most carry a slant.
- *Stories from a major media network always present both sides equally.* → **False** — nearly all present **one** perspective.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# Comparing multiple sources on one claim

When results disagree, evaluate them **side by side**:

1. **State the claim** in one sentence.
2. **Line up 3 sources** that address it.
3. For each, check: **who** wrote it, **what** they cite, **when** it was published, **which way** it leans.
4. Look for **corroboration** — do independent, credible sources agree?
5. **Weight** them: an expert-authored, well-sourced, center article outranks an anonymous, source-free, trending post.

The winner isn't the highest-ranked — it's the **best-supported**.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# Fact-check tools — match the tool to the fake

| Tool | What it verifies | Reach for it when... |
|---|---|---|
| **TinEye** | image origin & dates (reverse image) | a photo looks old, stolen, or staged |
| **Lead Stories** | **trending** false stories, fast | a story is exploding on your feed |
| **Climate Feedback** | climate-science claims (scientist network) | a viral post is about climate |
| **Our.news / Newstrition®** | a "nutrition label" credibility rating | you want an at-a-glance label on an article |

Each tool targets a **different kind of fake**: a doctored image, a trending hoax, junk science, or an unlabeled source.

---

## Sub-Lesson 03b: Evaluate Digital Sources & Multiple Results

# Extracting meaning from a notice or source

Evaluation also means reading a source **carefully** and reporting what it *actually* says — no more, no less.

**Example notice:** *"The swimming pool will be closed for renovation Oct 15–June 1. College swimming activities are suspended. The city recreation center is free to students who show a Student ID."*

**Accurate takeaways:**
- The pool is closed **Oct 15 through June 1** for renovation.
- College swim activities are **suspended**, but students can swim **free at the city rec center**.

**Inaccurate (over-reading):** "The college is replacing the pool with a rec center," "the city closed the pool," "students swim free **all year**." The notice never says those things.

---

## Sub-Lesson 03: Wrap-Up

# What you can now do

- **3.1 Construct an effective search** — combine **AND (narrows)**, **OR (broadens)**, **NOT (narrows)**; **nest** with parentheses to control logic; and choose the right engine: **Google** (websites), **TinEye** (images), **Shodan** (devices/IoT), **Shazam** (audio).
- **3.2 Evaluate sources & multiple results** — remember the engine **doesn't verify truth**; judge **credibility** (author, references, corroboration — never likes); **validate perspective** (bias); **compare 3 sources** on one claim; use **fact-check tools**; and **extract exact meaning** from a notice.

**Next:** the Walkthrough — you'll build a nested Boolean query, use each specialized engine, and compare three sources on one claim.
