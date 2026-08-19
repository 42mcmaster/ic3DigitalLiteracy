# Lesson 03: Information Literacy
## Answer Key — Graded Task A (Constructing Effective Searches)
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

*Teacher key with rationale. Query answers accept reasonable syntax variations (spacing, term order, `-word` vs. `NOT word`, capitalization of AND/OR/NOT) as long as the correct operator is used for the correct purpose and any required nesting is present.*

---

## Part 1: Warm-Up

**1. Narrows vs. broadens.**
A **narrowing** operator makes the result set **smaller/more specific** — **AND** (requires both terms) or **NOT** (excludes a term). A **broadening** operator makes it **larger** — **OR** (accepts either term). *Full credit: names one narrowing and one broadening operator correctly.*

**2. "Use NOT to broaden." T/F.**
**False.** NOT **excludes** a term, and excluding can only remove pages — so NOT **narrows**, it does not broaden. Only **OR** broadens. *(This is the single most-tested misconception in the lesson.)*

**3. Nesting.**
**Nesting** uses **parentheses** to group terms so the engine evaluates them together as one unit. The part **inside the parentheses is evaluated first**, then the engine works outward — exactly like order of operations in math.

---

## Part 2: Your Tasks

### A. Build-a-Boolean-Query

**4.** `"data analyst" AND Excel` — quotes lock the phrase; AND requires both.
**5.** `"project manager" AND SQL AND NOT Spanish` — **the classic exam answer.** Requires SQL, excludes Spanish. Accept `-Spanish` for `NOT Spanish`. Do **not** accept versions that exclude SQL or force Spanish in.
**6.** `Python OR JavaScript` — OR returns any one of the two (broadening).
**7.** `"software engineer" AND (React OR Angular) AND NOT internship` — must include a nested `(OR)` group and a NOT. Accept `internships`/`intern`.
**8.** *Sample:* `"marketing" AND remote AND (SEO OR "social media") AND NOT commission` — must combine **AND, a nested (OR) group, and NOT**. Accept any correct arrangement that requires one of the two skills, keeps it remote, and excludes commission-only.

### B. Predict-the-Results

**9.** **b) Pages that contain any one of the three words.** OR broadens to *either/any* term; it does not require all three and is not an exact phrase.

**10.** The set gets **smaller** at each step. `"web developer"` → adding `AND HTML` requires a second term (narrows) → adding `AND NOT WordPress` removes pages (narrows again). Results only shrink — which proves **NOT narrows**, because excluding a term can never add pages.

**11.** `(pediatric OR neonatal)` — the **OR** makes results **bigger**; **AND** ("nurse") and **NOT travel** make them **smaller**. *(Two of three operators narrow; only OR broadens.)*

### C. Narrows or Broadens? (yes/no)

**12.** AND narrows → **Yes**
**13.** NOT broadens → **No** (NOT narrows)
**14.** OR broadens → **Yes**
**15.** Another AND narrows → **Yes**

*Rationale: only Q13 is false — the classic "NOT broadens" trap.*

### D. Choose the Right Search Engine

**16.** Where a photo first appeared → **TinEye** (reverse image search)
**17.** Internet-connected devices / IoT → **Shodan**
**18.** Identify a song from audio → **Shazam**
**19.** List of websites matching keywords → **Google**

### E. Engine Facts (yes/no)

**20.** TinEye reports an image's first appearance → **Yes**
**21.** Shodan searches IoT devices → **Yes**
**22.** Shazam identifies a song from a mic sample → **Yes**
**23.** Google verifies fake/misleading news → **No** (Google only lists websites matching keywords; it does not verify truth)

---

## Quick Grading Notes

- **Q4–Q8 (queries):** award full credit when the *right operator* is used for the *right purpose*, even if spacing/order differs. Q7 and Q8 must show **parentheses** around the OR group. Common miss: forgetting the parentheses, or excluding a term the student actually wants (flipping AND/NOT).
- **Q5** is the signature item — the exact exam query. Watch for students who write `AND NOT SQL` (drops the skill they want) or `AND Spanish` (keeps what they wanted to exclude).
- **Q13 & Q23** are the highest-value discrimination items. A student who marks "NOT broadens" as Yes, or "Google verifies truth" as Yes, still holds the core misconceptions this lesson targets — reteach if missed.
