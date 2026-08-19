# Lesson 03: Information Literacy
## Study Guide
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

This is your complete reference for Domain 3 at **Level 3 — the Evaluation tier**. Level 1 asked you to *recognize* terms; Level 2 asked you to *apply* them; Level 3 asks you to **construct** a precise search from scratch and to **evaluate and compare** the sources it returns. You'll be handed a scenario and expected to build the right query, choose the right engine, and defend which of several competing sources is trustworthy.

Read it once through, then keep it open during the tasks and quizzes.

---

## 1. What Information Literacy Means at Level 3

**Information literacy** is the skill of (a) figuring out what you need, (b) constructing an efficient search to find it, and (c) evaluating whether what you found is true and which source to trust. At Level 3 it maps to two objectives:

- **3.1 — Construct an effective information search** (build the query, pick the engine)
- **3.2 — Evaluate digital information sources and multiple search results** (judge and compare what you find)

The big Level-3 mindset shift: **you are no longer a searcher who accepts results — you are an evaluator who constructs a precise query and then cross-examines every source it returns.**

---

## 2. Constructing an Effective Search (Objective 3.1)

A search engine reads certain words as **commands**, not as things to look for. Master these and you engineer the exact result set you need instead of drowning in a firehose.

### 2.1 Boolean logic — the three operators

- **AND** — results must contain **both** terms. Each AND you add **narrows** (shrinks) the result set. Google treats a plain space as AND by default.
- **OR** — results contain **either** term (or both). Each OR you add **broadens** (grows) the result set. Type OR in CAPS.
- **NOT** — **excludes** a term. Excluding can only remove pages, so NOT **narrows** the result set. In Google, NOT is often typed as a minus sign (`-word`); on the IC3 exam it is written as the word **NOT**.

> **The single most tested fact in this lesson:** **NOT does not broaden results — it narrows them.** Only **OR** makes a search bigger.

### 2.2 Boolean operator reference table

| Operator | Effect on result set | Meaning | Example | What it returns |
|---|---|---|---|---|
| **AND** | **Narrows** ↓ | both terms must appear | `"project manager" AND SQL` | pages with both terms |
| **OR** | **Broadens** ↑ | either term may appear | `SQL OR Python` | pages with SQL, Python, or both |
| **NOT** | **Narrows** ↓ | excludes the next term | `"project manager" AND NOT Spanish` | project-manager pages with no "Spanish" |

**Read the table twice.** Two of the three operators (**AND**, **NOT**) make results **smaller**. Only **OR** makes results **larger**. Exam statements that say "use NOT to broaden" or "use AND to broaden" are **false**.

### 2.3 The exam's Boolean yes/no drill

- *To narrow results, combine search terms using the **AND** operator.* → **Yes.**
- *To broaden results, exclude words using the **NOT** operator.* → **No.** NOT narrows, it does not broaden.
- *To broaden search results, combine alternative search terms using the **OR** operator.* → **Yes.**

### 2.4 Nesting with parentheses

When a query mixes operators, **parentheses** group terms so the engine evaluates them together — exactly like order of operations in math. This is called **nesting**.

```
"project manager" AND (SQL OR Python) AND NOT Spanish
```

- Solve the **parentheses first**: `(SQL OR Python)` = "either database skill," treated as one unit.
- Then apply the ANDs: the page must have "project manager" **and** that unit.
- Then apply NOT: drop any page mentioning "Spanish."

Without the parentheses, an engine can misread which terms the OR belongs to. **Nesting removes the ambiguity** and is a Level-3 expectation: you build nested queries *and* predict the results of one you're given.

### 2.5 Reading a nested query

Always evaluate **inside the parentheses first**, then work outward:

```
(laptop OR notebook) AND "16GB" AND NOT refurbished
```

1. `(laptop OR notebook)` → either word qualifies (broadening step)
2. `AND "16GB"` → must also mention 16GB (narrowing step)
3. `AND NOT refurbished` → remove refurbished listings (narrowing step)

### 2.6 The classic job-database example

**Scenario:** Search a job site for **"project manager"** positions using **SQL**, but you don't speak Spanish, and plain keywords returned Spanish-language and non-SQL results.

| Candidate query | Verdict | Why |
|---|---|---|
| `"Project Manager" AND SQL AND Spanish` | ✗ | forces Spanish jobs *in* |
| `"Project Manager" AND NOT SQL AND Spanish` | ✗ | drops SQL, keeps Spanish — backwards |
| `"Project Manager" AND NOT (SQL OR Spanish)` | ✗ | excludes SQL too — you *want* SQL |
| **`"Project Manager" AND SQL AND NOT Spanish`** | ✓ | requires SQL, excludes Spanish |

**Correct answer:** `"Project Manager" AND SQL AND NOT Spanish`. Read every AND and NOT before choosing — the wrong options usually flip a require/exclude.

---

## 3. Choosing the Right Search Engine (Objective 3.1)

Boolean logic only helps if you're in the **right tool**. The *type* of thing you're searching for decides the engine **before** you build any query. A text engine can't identify a song; Google can't see a device that isn't on a public page.

### 3.1 Specialized-search-engines table

| Engine | Searches by / for | What it returns | Use it when... |
|---|---|---|---|
| **Google** | keywords | a list of **website locations** matching the keywords | you need web pages / text information |
| **TinEye** | an **image** (upload or URL) | the **first appearance and subsequent appearances** of that image online, with dates | you need to trace where/when a picture came from |
| **Shodan** | internet-connected **devices** | **IoT devices** — smart TVs, webcams, routers, fridges, industrial controls, even power plants | you need to find connected devices, not web pages |
| **Shazam** | a short **audio** sample (via microphone) | the title of the **music, movie, advertisement, or TV show** | your "search term" is a sound, not a word |

### 3.2 What each engine does — in one line

- **Google** lists website locations matching keywords. It is a *finder*, **not** a *verifier*.
- **TinEye** is a **reverse image search** — it reports the first (and later) appearances of an image online.
- **Shodan** is the world's leading **IoT search engine**; security researchers use it to find connected devices Google can't reference.
- **Shazam** identifies music, movies, advertising, and TV shows from a short microphone sample.

### 3.3 The Google trap (very common exam item)

- *Shazam can identify the title of a song.* → **Yes.**
- *TinEye can report the first appearance of an image online.* → **Yes.**
- *Shodan lets you search smart TVs, power plants, fridges — any IoT device connected to the internet.* → **Yes.**
- *Google verifies fake or misleading news postings.* → **No.** Google only **lists websites matching keywords**; it does **not** judge truth. Verifying truth is the job of fact-check tools and human evaluation — never the search box.

---

## 4. Evaluating Sources & Multiple Results (Objective 3.2)

Evaluation splits into two jobs: judging a **single** source, and **comparing** several that disagree. A search engine returns a **ranked list**, not a verdict — ranking is based on keywords and popularity, **never** on truth. The evaluation is yours.

### 4.1 The engine does not fact-check

Burn this in: **a top result, a trending result, and a polished result can all be false.** Ranking, popularity, and design are **not** evidence. Search engines *find candidates*; **you** evaluate them.

### 4.2 Source-evaluation checklist (single source)

Run this before you trust or cite anything:

1. **Author & expertise** — a **named** author with relevant qualifications? *(not "anonymous")*
2. **References** — are the cited sources **findable and accessible**?
3. **Purpose / labeling** — is the piece labeled **news, opinion, analysis, or an ad**?
4. **Currency** — is the date **recent enough** for your need?
5. **Perspective / bias** — which way does the outlet **lean** (left / center / right)?
6. **Corroboration** — does at least one **independent, credible** source agree?
7. **Verification** — did a **fact-check tool** clear it (see 4.5)?

**Never counts as credibility:** how many **likes, shares, or how fast it's trending.** *Trending ≠ true; popular ≠ accurate; confident ≠ correct.* Fail two or more checks → find a better source.

### 4.3 Validating perspective (bias)

**Bias** is a leaning toward one perspective that colors how information is presented. Recognizing it is part of evaluation — it's context, not an accusation.

- **Left-wing bias** favors **social equality, liberalism, and revolutionary ideas.** → a **True** description of left bias.
- **Right-wing bias** favors **free enterprise, private ownership, and socially conservative ideas.** → a **True** description of right bias.

Two statements the exam marks **False**:

- *All stories published on the Internet have a neutral perspective.* → **False.** Most carry a slant.
- *Stories published by a major media network always present both sides equally.* → **False.** Nearly all present **one** perspective.

### 4.4 Comparing multiple sources on one claim

When results disagree, evaluate them **side by side** instead of trusting the top hit:

1. **State the claim** in one sentence.
2. **Line up three sources** that address it.
3. For each, record **who** wrote it, **what** it cites, **when** it was published, and **which way** it leans.
4. Check for **corroboration** — do independent, credible sources agree?
5. **Weight** them: an expert-authored, well-sourced, recent, center source outranks an anonymous, source-free, trending post.

The winner is the **best-supported** source — not the highest-ranked one.

A quick way to keep the comparison honest is to give each source a point for every credibility check it passes:

| Check | Source 1 | Source 2 | Source 3 |
|---|---|---|---|
| Named expert author | ? | ? | ? |
| Accessible references | ? | ? | ? |
| Recent enough date | ? | ? | ? |
| Balanced / centered lean | ? | ? | ? |
| Corroborated elsewhere | ? | ? | ? |

Fill in a point for each **Yes**, total the columns, and the highest score is your best-supported source. Notice that "how many likes" and "search ranking" are **not** rows in this table — on purpose. Popularity is never a scoring criterion.

### 4.5 Fact-check / evaluation tools

| Tool | URL | What it verifies | Reach for it when... |
|---|---|---|---|
| **TinEye** | tineye.com | **image origin & dates** (reverse image search) | you suspect a photo is old, stolen, or staged |
| **Lead Stories** | leadstories.com | **trending** false stories, fast — motto *"Just because it's trending doesn't mean it's true"* | a story is exploding across your feed right now |
| **Climate Feedback** | climatefeedback.org | **climate-science** claims, via a worldwide **network of scientists** | a viral claim is about climate change |
| **Our.news / Newstrition®** | our.news | an interactive **"nutrition label"** credibility rating on any story (app, site, browser extension) | you want an at-a-glance credibility label on an article |

**Match the tool to the fake:** a doctored image → **TinEye**; a trending hoax → **Lead Stories**; junk climate science → **Climate Feedback**; an unlabeled source → **Our.news / Newstrition**.

### 4.6 Extracting meaning from a notice or source

Evaluation also means reading carefully and reporting **only what a source actually says** — never more.

**Worked example.** A flyer reads: *"Beginning October 15th, the swimming pool will be closed for renovation until June 1st. All college-sponsored swimming activities are suspended until the renovation is complete. City officials have offered to make the recreation center available at no charge to students who show their Student ID Cards."*

- **Accurate takeaway 1:** The pool is closed **October 15 through June 1** for renovation.
- **Accurate takeaway 2:** College swim activities are **suspended**, but students may swim **free at the city rec center** with a Student ID.
- **Over-reading (wrong):** "The college is **replacing** the pool with a rec center." "The **city** closed the pool." "Students swim free **all year**." The notice never says any of these — they add claims that aren't in the text.

The skill: separate what the source **states** from what you **assume**.

---

## 5. Worked Scenarios

**Scenario A — Construct the query.**
*Need: project-manager jobs using SQL, not Spanish-language.*
Answer: `"Project Manager" AND SQL AND NOT Spanish`. AND requires SQL; NOT excludes Spanish. Both AND and NOT narrow.

**Scenario B — Predict the effect of each operator.**
*Query built up as `pm` → `pm AND SQL` → `pm AND SQL AND NOT Spanish` → `pm AND (SQL OR Python) AND NOT Spanish`.*
Answer: results shrink at each AND and at NOT; they grow only when `OR` is added inside the parentheses. **Only OR broadens.**

**Scenario C — Nesting.**
*Need: laptops or notebooks with 16GB, no refurbished.*
Answer: `(laptop OR notebook) AND "16GB" AND NOT refurbished`. Solve the parentheses first, then the ANDs, then the NOT.

**Scenario D — Pick the engine.**
*"Where did this photo first appear?"* → **TinEye.** *"Find internet-connected fridges and webcams."* → **Shodan.** *"Name this song from a clip."* → **Shazam.** *"List web pages about a topic."* → **Google.**

**Scenario E — Google verifies truth?**
*"Google will tell me whether this news story is fake."* → **No.** Google lists websites matching keywords; it does not verify truth. Use fact-check tools and corroboration.

**Scenario F — Validate perspective.**
*"A left-wing bias favors social equality, liberalism, and revolutionary ideas."* → **True.** *"All internet stories are neutral."* → **False.** *"A major network always shows both sides."* → **False.**

**Scenario G — Compare three sources.**
*Three articles disagree on a claim.* Trust the one with a **named expert author**, **accessible references**, a **recent date**, a **centered lean**, and **corroboration** — not the top-ranked or most-liked.

**Scenario H — Match the fact-check tool.**
*A "live" disaster photo looks familiar* → **TinEye.** *A shocking story is trending now* → **Lead Stories.** *A viral climate claim* → **Climate Feedback.** *Want a nutrition-label rating on an article* → **Our.news / Newstrition.**

**Scenario I — Extract meaning.**
*The pool flyer.* Report only stated facts (closed Oct 15–June 1; activities suspended; free city rec center with ID). Reject over-readings (replacing the pool, city closed it, free all year).

---

## 6. Quick-Reference Cheat Sheet

- **AND narrows. OR broadens. NOT narrows.** Only **OR** grows a search.
- **Nest with parentheses** — solve `(...)` first, then work outward.
- **Right engine first:** Google (websites) · TinEye (images) · Shodan (devices/IoT) · Shazam (audio).
- **Google does NOT verify truth** — it only lists websites matching keywords.
- **Credibility** = author, references, corroboration, currency, labeling — **never** likes/shares/trending.
- **Bias:** left = social equality/liberalism/revolutionary; right = free enterprise/private ownership/conservative. Not all stories are neutral; major networks usually show one side.
- **Compare 3 sources** on one claim; the winner is the **best-supported**, not the highest-ranked.
- **Fact-check tools:** TinEye (image), Lead Stories (trending hoax), Climate Feedback (climate), Our.news/Newstrition (nutrition label).
- **Extract meaning** = report only what the source states; reject over-readings.

---

## VOCABULARY

- **Information literacy** — the skill of identifying an information need, constructing an efficient search, and evaluating the truth and trustworthiness of what you find.
- **Construct a search** — deliberately engineer a query (operators, nesting, engine choice) so it returns only what you need.
- **Boolean operators** — AND, OR, NOT; logic words that combine or exclude search terms.
- **AND** — both terms must appear; **narrows** results (Google's default for a space).
- **OR** — either term (or both) may appear; **broadens** results. Type in CAPS.
- **NOT** — excludes the following term; **narrows** results. Often typed as a minus sign (`-`) in Google.
- **Nesting** — grouping terms with parentheses so the engine evaluates them together, solving the inside first.
- **Query** — the complete search string you submit, including operators and symbols.
- **Search engine** — a tool that finds information of a specific type (pages, images, devices, or audio).
- **Google** — a keyword search engine that lists website locations matching keywords; it does **not** verify truth.
- **TinEye** — a reverse image search engine that reports the first and subsequent appearances (and dates) of an image online.
- **Reverse image search** — searching *by an image* to find where and when it appeared.
- **Shodan** — the leading IoT search engine; indexes internet-connected devices (smart TVs, webcams, routers, fridges, industrial systems) rather than web pages.
- **IoT (Internet of Things)** — everyday devices connected to the internet.
- **Shazam** — an audio-identification engine that names music, movies, advertising, and TV shows from a short microphone sample.
- **Digital artifact** — any piece of digital content (article, image, video, notice) that can be evaluated.
- **Credibility** — how trustworthy a source is, based on author, references, and methods — not popularity.
- **Veracity** — truthfulness; whether a claim is actually accurate.
- **Corroboration** — independent confirmation of a claim by another credible source.
- **Bias** — a leaning toward one perspective that shapes how information is presented.
- **Left-wing bias** — favors social equality, liberalism, and revolutionary ideas.
- **Right-wing bias** — favors free enterprise, private ownership, and socially conservative ideas.
- **Perspective validation** — checking which way a source leans and whether it presents one side or several.
- **Lead Stories** — a fact-check site targeting trending false content ("Just because it's trending doesn't mean it's true").
- **Climate Feedback** — a worldwide network of scientists fact-checking climate-change coverage.
- **Our.news / Newstrition®** — an interactive "nutrition label" credibility tool for news stories.
- **Extracting meaning** — reporting only what a source actually states, without over-reading or adding claims.

---

## IC3 OBJECTIVES COVERED

- **3.1 — Construct an Effective Information Search:** combining Boolean operators (AND narrows, OR broadens, **NOT narrows**), nesting operators with parentheses to control logic, building and predicting the results of a query (e.g., `"Project Manager" AND SQL AND NOT Spanish`), and choosing the correct search engine for the information type — **Google** (websites/keywords), **TinEye** (reverse image), **Shodan** (IoT/connected devices), **Shazam** (audio) — including the fact that Google lists websites but does **not** verify truth. *(Sections 2, 3.)*
- **3.2 — Evaluate Digital Information Sources and Multiple Search Results:** judging a single source's credibility (author, references, corroboration, currency, labeling — never likes/shares/trending), validating perspective/bias (left vs. right; not all stories neutral; major networks present one side), comparing multiple sources on one claim to pick the best-supported, using named fact-check tools (TinEye, Lead Stories, Climate Feedback, Our.news/Newstrition), and extracting the exact meaning from a notice or source without over-reading. *(Section 4.)*
