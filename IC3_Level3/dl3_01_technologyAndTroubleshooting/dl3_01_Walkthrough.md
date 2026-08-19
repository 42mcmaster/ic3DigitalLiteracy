# Lesson 01: Technology & Troubleshooting
## Walkthrough
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

## What We're Doing

Level 3 is the evaluation level. You already know what a smartphone and a router are — now you have to *judge* which device fits a job, *diagnose* a dead connection in a professional order, and *read* the technical facts a support tech would ask you for. This walkthrough puts your hands on all of it: you'll match devices to real needs, run the actual network-troubleshooting sequence at a command prompt (`ipconfig`, `ping`, `tracert`), find your Windows system information the way support expects, and convert file-size units the way the exam asks.

Work through each part in order. When you hit a reflection question, type your answer in the `YOUR ANSWER:` block before moving on. If a command isn't available on your lab machine, read the sample output provided and reason through it — the *thinking* is what's graded on the exam, not whether the lab Wi-Fi cooperates today.

You will need: the school computer, access to the Command Prompt (or a screenshot your teacher provides), your phone if allowed, and the Study Guide open in another window.

---

## Part 1 — Evaluate: Match Each Device to Its Job

You are the tech consultant. Three people describe what they need. You recommend the right device and defend it.

**Guided steps:**
1. Read each need below and write the best device: **Desktop, Tablet/Notebook, or Smartphone.**
   - A. "I need to check email, send texts, and take voice calls even where there's no Wi-Fi."
   - B. "I need something portable for class that takes notes, reaches the cloud, and runs most office apps."
   - C. "I need to merge and edit large client videos for a website."
2. For each, name the one trade-off that made your choice (power, portability, or connectivity).

**What to notice:** The heavy media job (C) needs the **desktop** — the most processing power and storage. The go-anywhere calling job (A) needs the **smartphone**, the only one with cellular calls/texts without Wi-Fi. A **tablet** is great for B but **cannot** handle large video editing — not enough memory or processor speed. That tablet-vs-video trap shows up on the exam almost every time.

**Reflection:** Which device did you pick for the video-editing client, and why is a tablet the *wrong* answer for that job specifically?

```
YOUR ANSWER:

```

**Reflection:** Someone claims "a tablet is enough to edit large videos for my clients." Answer Yes or No and justify it in one sentence using the words *processor* or *memory*.

```
YOUR ANSWER:

```

---

## Part 2 — Evaluate: Pick the Right Software Tool

Now you judge software the same way — match the tool to the purpose.

**Guided steps:** For each need, choose the best tool and jot why the others are wrong.
1. Webcast a museum field trip live to classmates who can't attend. (Options: PowerPoint, **Zoom**, Chrome, InDesign)
2. Capture and edit video, audio, and images together. (Options: Microsoft Office, Google Docs, **Adobe Creative Suite**, Apple iWork)
3. Build tables, charts, and visuals from raw data. (Options: Affinity Designer, **Google Sheets/Excel**, QuickBooks, Illustrator)
4. Quickly produce an organizational chart. (Options: **PowerPoint (SmartArt)**, QuickBooks, Illustrator, Excel)
5. Compose a flowchart. (Options: Affinity, **SmartDraw**, QuickBooks, **Microsoft Visio**, Illustrator)

**What to notice:** Every right answer is the tool *built for that purpose*. Zoom streams live video; Adobe Creative Suite is the media powerhouse; spreadsheets (Excel/Sheets) make data charts; PowerPoint's **SmartArt** spins up hierarchy diagrams; **Visio** and **SmartDraw** are the flowchart tools. The distractors are always real programs — just wrong for the job.

**Reflection:** Your teacher needs a live webcast of a field trip. Which tool, and why is PowerPoint the wrong pick even though it's presentation software?

```
YOUR ANSWER:

```

---

## Part 3 — Troubleshoot: Run the Network Sequence

The Internet is down in the lab. You will diagnose it in the exact professional order.

**Guided steps (do the ones your lab allows; reason through the rest):**
1. **Check the hardware** — are the cables seated and the switch/router powered on and lit? Note what you see.
2. Open the **Command Prompt** (Windows: type `cmd` in the Start search box).
3. Type **`ipconfig`** and press Enter. Find three lines: your **IPv4 Address**, your **Default Gateway**, and your **DNS Server**.
   - If the IPv4 address **starts with 169**, you did *not* get a valid IP. Try `ipconfig /release` then `ipconfig /renew`.
4. **`ping` your Default Gateway** (the router's IP from step 3). Did it reply?
5. **`ping 8.8.8.8`** (Google DNS). A reply means your hardware path is good all the way out.
6. If a ping fails, run **`tracert 8.8.8.8`** to see which **hop** the traffic dies at.

Sample ipconfig output to practice on if the lab is fine:
```
IPv4 Address. . . . . . . . . . . : 169.254.11.5
Default Gateway . . . . . . . . . : 192.168.1.1
DNS Servers . . . . . . . . . . . : 192.168.1.1
```

**What to notice:** A **169** address means the router isn't handing out an IP — release/renew is your move. The **Default Gateway** is your router; pinging it tests your local hardware. Pinging **8.8.8.8** tests the path to the wider Internet. If **everything responds**, the problem isn't hardware — it's **software** (or DNS). You never jump straight to "call the ISP."

**Reflection:** In the sample output above, what single detail tells you the computer has a problem, and what two commands do you run to try to fix it?

```
YOUR ANSWER:

```

**Reflection:** You can ping 8.8.8.8 successfully but websites still won't load by name. Which step of the workflow is the likely culprit, and what would you try?

```
YOUR ANSWER:

```

---

## Part 4 — Order the Full Troubleshooting Workflow

Lock in the sequence you'll be tested on.

**Guided steps:** Put these six actions in order 1–6 without looking back:
`Contact your ISP` · `Use ping or tracert` · `Check the hardware` · `Check virus and malware protection` · `Use ipconfig` · `Perform a DNS check`

```
YOUR ANSWER:
1.
2.
3.
4.
5.
6.
```

**What to notice:** The correct order is **Check hardware → ipconfig → ping/tracert → DNS check → Contact ISP → Check virus & malware protection.** You move from the most physical, most likely, cheapest-to-check thing outward. Contacting the ISP comes late — only after your side is proven clean.

**Reflection:** Why does "Check the hardware" come first and "Contact your ISP" come near the end? Answer in one sentence about cost and likelihood.

```
YOUR ANSWER:

```

---

## Part 5 — Troubleshoot a Smartphone

Your phone stopped receiving texts and won't place calls after a long drive.

**Guided steps:**
1. Write the very **first** thing you should try.
2. List, in order, what you'd try *after* that if it didn't work: reseat/replace SIM, call technical support, factory reset.
3. On your phone (if allowed), find where the **default browser** setting lives (Settings → Default apps on Android; Settings → the browser → Default Browser App on iPhone).

**What to notice:** The first move is always **power off and back on** — a reboot clears most phone issues, *especially after moving between cell towers*. Everything else (SIM, support, factory reset) is more effort or more destructive, so it waits. Notice the same "cheapest, least destructive fix first" rule you used for the network.

**Reflection:** Why is "power off and back on" the correct *first* step here instead of a factory reset, and what does moving between cell towers have to do with it?

```
YOUR ANSWER:

```

---

## Part 6 — Read Windows System Info & Convert File Sizes

Finish with the software-concept facts a support tech expects you to know.

**Guided steps (Windows system info):**
1. Open **Settings**.
2. Go to **System → About** (or search "About your PC").
3. Read and record: **Processor**, installed **RAM**, system type, and **Windows edition/version**.

**Guided steps (file-size conversion):** Using base-1,000 (1 MB = 1,000 KB, and so on up to PB), rank these from **smallest to largest**:
`32 GB` · `8 TB` · `128 MB` · `4 PB`

```
YOUR ANSWER (ranking, smallest → largest):

```

**What to notice:** On Windows, device and system information lives under **Settings → About** — not "System Info" or "File → Info." For file sizes, each step up is **1,000×** the last: KB → MB → GB → TB → PB. Convert everything to one unit before comparing, and **4 PB** is by far the largest here.

**Reflection:** Support asks for your processor, RAM, and OS version. Give the exact menu path where you'd find all three, and explain why gathering it *before* you call saves time.

```
YOUR ANSWER:

```

**Reflection:** Which is bigger, **8 TB or 4 PB**, and how many TB is 4 PB? Show the conversion.

```
YOUR ANSWER:

```

---

## Completion Checklist

- [ ] I matched all three needs to the right device and explained why a tablet can't edit large video.
- [ ] I picked the correct software tool for a webcast, media editing, data charts, an org chart, and a flowchart.
- [ ] I ran (or reasoned through) `ipconfig`, identified a 169 address, and know the release/renew fix.
- [ ] I used `ping` on the gateway and 8.8.8.8 and know when to switch to `tracert`.
- [ ] I put the six-step troubleshooting workflow in the correct order.
- [ ] I identified the correct first step for a misbehaving smartphone and the order of the rest.
- [ ] I found Windows system info under Settings → About and can name processor/RAM/OS.
- [ ] I ranked file sizes from KB to PB correctly and converted 4 PB to TB.
- [ ] I answered every `YOUR ANSWER:` reflection block above.
