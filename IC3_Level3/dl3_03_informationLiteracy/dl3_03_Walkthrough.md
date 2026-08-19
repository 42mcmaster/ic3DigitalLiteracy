# Lesson 03: Information Literacy
## Guided Walkthrough
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

## What We're Doing

This is the Level 3 hands-on tour. You won't just *recognize* good technique — you'll **construct** and **evaluate** like a professional researcher. You'll do three things, in order:

1. **Construct a nested Boolean query** and watch AND/OR/NOT change your results — proving to yourself that NOT *narrows*.
2. **Choose and use the right specialized engine** — TinEye (image), Shodan (device), Shazam (audio) — matching each tool to the type of thing you're searching for.
3. **Compare three sources on a single claim** and defend which one you'd trust.

You only need a web browser. Type the searches yourself — don't just read them — and fill in every `YOUR ANSWER:` block. Those are what your teacher grades.

> Reminder: these are practice searches on the open web. Stick to school-appropriate topics. Do **not** upload personal photos to image tools, and do **not** try to access any device you find on Shodan — you're reading about it, not touching it.

---

## Part 1 — Construct a Nested Boolean Query

Open Google in one tab. We'll build a job-style search step by step and watch the result count move. Use the topic **"project manager"** (or another role with your teacher's OK).

### Step 1 — The lazy keyword search

Type just: `project manager`

Look at the result count near the top.

**What to notice:** Millions of results — postings in other languages, roles that have nothing to do with your skills. This is a firehose, not an answer.

### Step 2 — Narrow with AND

Type: `"project manager" AND SQL`

**What to notice:** Far fewer results. Every AND **narrows** — the page must now contain *both* "project manager" and SQL. Adding conditions with AND makes the set smaller and more specific.

**YOUR ANSWER:** Did the number of results go up or down when you added `AND SQL`? Why does that prove AND narrows?
```
[ your answer here ]
```

### Step 3 — Exclude with NOT

Type: `"project manager" AND SQL AND NOT Spanish`

(In Google you can type `-Spanish` instead of `NOT Spanish`; on the IC3 exam it's written `NOT`.)

**What to notice:** Spanish-language postings disappear and the count drops **again**. This is the big one: **NOT does NOT broaden — it narrows.** Excluding a word can only remove pages, never add them.

**YOUR ANSWER:** After adding `NOT Spanish`, did results increase or decrease? Explain why "NOT broadens results" is FALSE.
```
[ your answer here ]
```

### Step 4 — Broaden with OR

Type: `"project manager" AND (SQL OR Python) AND NOT Spanish`

**What to notice:** The count ticks **up** compared to Step 3 — because `(SQL OR Python)` now accepts *either* database skill. OR is the **only** operator that broadens. The parentheses **nest** the OR so it's solved as one unit before the ANDs apply.

### Step 5 — Read the nesting out loud

Look at your Step 4 query and translate it into plain English, evaluating the parentheses first:

> "Find pages with the exact phrase *project manager*, that mention **either** SQL **or** Python, and that do **not** mention Spanish."

**What to notice:** Change `(SQL OR Python)` to just `SQL OR Python` with no parentheses and the logic gets ambiguous — the engine may not know which terms the OR belongs to. **Nesting removes the ambiguity.**

**YOUR ANSWER:** Which single operator in your query is the only one that made results *bigger*? Which two made them *smaller*?
```
Broadened (bigger): ______    Narrowed (smaller): ______ and ______
```

**YOUR ANSWER:** Build ONE nested query for this need: *"Find remote data-analyst jobs that use Tableau or PowerBI, but not internships."* Write it exactly as you'd type it, with parentheses:
```
[ your query here ]
```

---

## Part 2 — Choose and Use the Right Specialized Engine

Boolean logic only helps if you're in the right tool. In this part you'll match a search **need** to the correct **engine**, then try one.

### Step 1 — Match the need to the engine

For each situation, name the engine: **Google**, **TinEye**, **Shodan**, or **Shazam**.

- You want websites that match the keywords *career center Medina* → ______
- You want to know where a suspicious news photo first appeared online → ______
- You want to find internet-connected webcams, smart TVs, or IoT devices → ______
- You hear a song in a video and want its title from a short audio sample → ______

**YOUR ANSWER:**
```
1: ______   2: ______   3: ______   4: ______
```

**What to notice:** Google indexes **pages**, TinEye indexes **images**, Shodan indexes **devices**, Shazam indexes **audio fingerprints**. The *type* of thing you're searching decides the engine before any query is built.

### Step 2 — Reverse image search with TinEye

Go to **tineye.com**. Find a school-appropriate news photo online, right-click → **Copy image address**, and paste the URL into TinEye. (Do **not** upload personal photos.)

**What to notice:** TinEye reports the **first appearance** and later appearances of that image, with dates. If a "photo from today" actually first appeared years ago on a different story, you've caught a misused image in about ten seconds.

**YOUR ANSWER:** What was the **earliest date** TinEye found for your image? Does that match the story currently using it?
```
[ your answer here ]
```

### Step 3 — Know what Shodan and Shazam are for

You won't operate a device on Shodan in class, but you must be able to say what each engine does.

**YOUR ANSWER:** In one sentence each, explain what **Shodan** searches for and what **Shazam** searches for. Then explain why **Google cannot verify whether a news story is true**.
```
Shodan: ______
Shazam: ______
Why Google can't verify truth: ______
```

---

## Part 3 — Compare Three Sources on One Claim

Now the Level 3 evaluation skill: when sources disagree, decide which to trust.

### Step 1 — State the claim

Pick a current, school-appropriate factual claim (e.g., "City X is banning gas-powered leaf blowers next year"). Write it in one sentence.

**YOUR ANSWER:**
```
Claim: ______
```

### Step 2 — Line up three sources

Search the claim and open **three different sources** that address it. For each, record: **who** wrote it (named author?), **what** it cites (accessible sources?), **when** it was published, and **which way** it leans (left / center / right).

**YOUR ANSWER:**
```
Source 1 — author: ____  cites sources: Y/N  date: ____  lean: ____
Source 2 — author: ____  cites sources: Y/N  date: ____  lean: ____
Source 3 — author: ____  cites sources: Y/N  date: ____  lean: ____
```

### Step 3 — Weigh them and pick a winner

**What to notice:** The most trustworthy source usually has a **named expert author**, **accessible references**, a **recent date**, and sits **nearer the center** — and is **corroborated** by at least one of the others. The highest-ranked Google result is **not** automatically the winner.

**YOUR ANSWER:** Which source would you trust most, and why? Name at least two concrete reasons (author, references, date, lean, or corroboration). Explicitly state why you did **not** decide based on ranking, likes, or trending speed.
```
[ your answer here ]
```

### Step 4 — Extract the exact meaning

Re-read your winning source and write **only what it actually says** — no over-reading.

**YOUR ANSWER:** Write two accurate takeaways from the source, and one statement that would be **over-reading** it (claiming something the source never says).
```
Accurate 1: ______
Accurate 2: ______
Over-reading (do NOT claim this): ______
```

---

## Completion Checklist

- [ ] I ran the keyword → AND → NOT → OR sequence and saw the result count change each time
- [ ] I proved to myself that AND narrows, NOT narrows, and only OR broadens
- [ ] I built one nested query using parentheses
- [ ] I matched all four search needs to the right engine (Google / TinEye / Shodan / Shazam)
- [ ] I ran a reverse image search on TinEye and read the earliest-seen date
- [ ] I explained what Shodan and Shazam search for, and why Google can't verify truth
- [ ] I compared three sources on one claim and defended a winner without using likes or ranking
- [ ] I extracted two accurate takeaways and identified one over-reading
- [ ] I filled in every `YOUR ANSWER:` block in my own words
