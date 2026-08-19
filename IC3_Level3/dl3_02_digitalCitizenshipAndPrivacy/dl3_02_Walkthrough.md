# Lesson 02: Digital Citizenship & Privacy
## Walkthrough
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

## What We're Doing

You're not memorizing definitions today — you're making calls. In this guided tour you'll play the role of someone who was handed real information about **other people** and has to decide what's safe, what's legal, and what's a trap.

By the end you will have:
- Picked out the PII hiding in a plain-looking spreadsheet
- Decided what you're allowed to share about other people
- Spotted a phishing/spoofing attempt by reading the clues
- Run a real situation through a digital-citizenship checklist

Work through each part in order. When you see **YOUR ANSWER:**, actually write something — that's where the thinking happens. This is a tour, not a graded task, so it's safe to be wrong here and fix your thinking before the real tasks.

---

## Part 1 — Find the PII in a Dataset

You're volunteering for the school's robotics club. The advisor emails you a roster so you can build a contact sheet. Here are three rows:

```
Name            | Grade | Email                  | Cell         | DOB        | T-Shirt
--------------------------------------------------------------------------------------
Maria Alvarez   | 11    | malvarez@student.edu   | 330-555-0182 | 03/14/2008 | M
Devon Clark     | 12    | dclark@student.edu     | 330-555-0147 | 11/02/2007 | L
Priya Nair      | 11    | pnair@student.edu      | 330-555-0199 | 06/21/2008 | S
```

Go column by column and label each one as **Direct PII**, **Indirect PII**, or **Not PII**.

**What to notice:** Name, email, and cell number are **direct identifiers** — each one points at a specific person by itself. Date of birth is **indirect** — a birthday alone isn't unique, but **full name + DOB** together is a powerful identity-theft combination. Grade and T-shirt size are **not PII** on their own; they don't identify anyone.

**What to notice:** The whole roster is more sensitive than any single cell. This is the Level 3 idea of *combination* — harmless-looking pieces become identifying when you stack them. That's why you protect the **dataset**, not just the "scary" columns.

> **YOUR ANSWER:** List which columns you'd call Direct PII, which Indirect PII, and which Not PII. Then answer: which single column would do the most damage if it leaked, and why?
>
> _______________________________________________
>
> _______________________________________________

---

## Part 2 — Decide What's Safe to Share About Others

The advisor asks you to "post something on the club's public Instagram to celebrate the team." You want to help — but this is **other people's** PII now, and you're responsible for it.

Here are four things you *could* post. For each, decide **Safe** or **Not Safe**:

1. A team photo with the caption "Meet our 2026 robotics team!"
2. "Congrats to Maria Alvarez (330-555-0182) — text her to join!"
3. "Our team has 3 juniors and 1 senior."
4. A screenshot of the full roster spreadsheet.

**What to notice:** #1 is generally fine *if* the school has photo-release permission — a group celebration photo shares almost no sensitive PII. #3 shares **aggregate** data (counts), which identifies no one. Those are the safe ones.

**What to notice:** #2 publishes a **phone number** to the whole internet without permission — that's exposing someone else's direct PII, and it invites harassment. #4 dumps **everyone's** PII at once. Both are clear "Not Safe." Notice the rule you're using: *collect and share only what's needed for the purpose.* The purpose was "celebrate the team," and neither a private cell number nor the full roster is needed for that.

> **YOUR ANSWER:** Mark each of the four Safe / Not Safe. For every "Not Safe," write one sentence explaining what PII rule it breaks.
>
> _______________________________________________
>
> _______________________________________________

---

## Part 3 — Spot the Phishing / Spoofing Attempt

The next morning you get this email:

```
From: Student Accounts <support@student-edu-verify.com>
Subject: URGENT: Your school account will be closed in 24 hours

Dear Student,

We detected suspicious activity on your account. To keep your
account active, you must verify your login immediately.

Click here to confirm your username and password:
  http://student-edu-verify.com/login

Failure to verify will result in permanent account deletion.

- The IT Team
```

Read it like an investigator. Circle the red flags before you scroll on.

**What to notice:** Count the phishing signals. (1) **Urgency and threat** — "24 hours," "permanent deletion" — designed to make you act before you think. (2) The **sender domain** is `student-edu-verify.com`, not your real school domain. (3) It **asks for your username and password** — legitimate companies *never* ask for your password by email. (4) The **link** goes to that same fake domain. Any one of these is suspicious; all four together is a textbook phishing attempt.

**What to notice:** If this same message arrived as a **text**, it would be **smishing**; as a **phone call** saying "press 1 to verify," it would be **vishing**. Same scam, different channel. And if the "From" name had been spoofed to look exactly like a real teacher you know, that's **spoofing** layered on top to earn your trust.

> **YOUR ANSWER:** List the specific red flags you found (aim for at least three). Then write what you would actually *do* with this email — and who, if anyone, you'd report it to.
>
> _______________________________________________
>
> _______________________________________________

---

## Part 4 — Apply a Digital-Citizenship Checklist

Here's a messier situation. A classmate texts you: *"Someone made a second Instagram using my name and my profile pic and is DMing my friends asking for money. What do I do??"*

Run it through the digital-citizenship checklist:

1. **Name the behavior.** What kind of activity is this?
2. **Is it harmful/illegal, or just annoying?**
3. **Where does it get reported?**
4. **What should your classmate NOT do?**

**What to notice:** Step 1 — duplicating someone's profile to impersonate them is **spoofing**, and using it to ask friends for money crosses into **internet fraud**. Step 2 — this is genuinely harmful and should be reported (unlike, say, a store asking for an account to give discounts, which is normal and legal). Step 3 — report the fake account to **the platform** (Instagram), because that's the service being abused; if money actually changed hands, it can also go to the **IC3**.

**What to notice:** Step 4 matters just as much. Your classmate should **not** "log in to verify" through any link a stranger sends, should **not** reuse the same password now that an account is targeted, and should warn friends **not** to send money. Good digital citizenship is partly recognizing the threat and partly not making it worse.

> **YOUR ANSWER:** Write your four answers. Then add one prevention step your classmate could take so this is less damaging next time (hint: think MFA and unique passwords).
>
> _______________________________________________
>
> _______________________________________________

---

## Completion Checklist

- [ ] I labeled every column of the roster as Direct PII, Indirect PII, or Not PII
- [ ] I explained why combining harmless fields can still identify someone
- [ ] I judged all four Instagram posts as Safe / Not Safe with reasons
- [ ] I found at least three red flags in the phishing email
- [ ] I can explain the difference between phishing, smishing, vishing, and spoofing
- [ ] I ran the impersonation situation through the digital-citizenship checklist
- [ ] I named the correct place to report the harmful behavior
- [ ] I listed a prevention step (MFA / unique passwords)
