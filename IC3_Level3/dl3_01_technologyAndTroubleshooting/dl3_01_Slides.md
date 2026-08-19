---
marp: true
theme: default
class: invert
paginate: true
---

# Lesson 01: Technology & Troubleshooting
## Slides
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

# Technology & Troubleshooting

Level 3 is the **evaluation** level. Nobody asks you to *name* a smartphone anymore.

- **Evaluate** hardware and software and pick the right one for a real need
- **Troubleshoot** a dead Internet connection in a professional, ordered way
- **Understand** the software concepts a working IT person is expected to know

*Three objectives: 1.1, 1.2, 1.3 — judgment, not memorization.*

---

## Sub-Lesson 01a: Evaluate Devices for a Need

# Match the Device to the Job

The exam hands you three needs and three devices. You judge the fit.

| The need | Best device |
|---|---|
| Check email, text, and take voice calls **without Wi-Fi** | **Smartphone** |
| Portable for class, note taking, cloud, runs most office apps | **Tablet** (or notebook) |
| Merge and edit **large videos** for a client's website | **Desktop Computer** |

The heavy job (video editing) needs the powerful device. The go-anywhere job needs the pocket device.

---

## Sub-Lesson 01a: Evaluate Devices for a Need

# Device Trade-Offs

Every device is a trade between **power**, **portability**, and **connectivity**.

| Device | Strength | Weakness |
|---|---|---|
| **Desktop** | Most processing power & storage; best for heavy media work | Not portable |
| **Tablet / Notebook** | Portable, cloud, most office apps | Not enough power for large video editing |
| **Smartphone** | Fits in a pocket; cellular calls/texts without Wi-Fi | Small screen; limited for big projects |

**A tablet cannot merge and edit large videos** — not enough memory or processor speed. That's a favorite trap.

---

## Sub-Lesson 01a: Evaluate Devices for a Need

# "Does This Device Meet the Requirement?" (Yes/No)

Level 3 flips the matching question into a judgment call.

- A **smartphone** *can* check email, send messages, and take voice calls without Wi-Fi → **Yes**
- A **tablet** is enough to merge and edit large client videos → **No** (use a desktop)
- A **notebook** is portable, supports the cloud, and runs most office apps → **Yes**

Read the *need* and the *device* separately, then decide if they honestly match.

---

## Sub-Lesson 01b: Evaluate Software

# Suites vs. Specialized Tools

**Software suite** = a bundle of related programs (Office = Word, Excel, PowerPoint). **Specialized tool** = one program built for one job.

| Need | Right software |
|---|---|
| Produce a **webcast** of a field trip | **Zoom** (web video conferencing) |
| Capture/edit **video, audio, and images** | **Adobe Creative Suite** |
| Build **spreadsheets, charts, business graphics** | **Google Sheets** / **Microsoft Excel** |
| Quick **organizational chart** (hierarchy) | **Microsoft PowerPoint** (SmartArt) |
| Compose a **flowchart** | **Microsoft Visio** / **SmartDraw** |

Pick the tool the job was *made for* — not the one you happen to know.

---

## Sub-Lesson 01b: Evaluate Software

# Reading the Software Question

Distractors are always plausible-but-wrong.

- **Webcast:** PowerPoint makes slides, Chrome is a browser, InDesign is layout — only **Zoom** streams live video.
- **Business graphics / raw data:** Illustrator and Affinity are for art, QuickBooks is accounting — spreadsheets (**Excel, Sheets**) make the charts.
- **Browser add-on to translate a page:** **Google Translate** extension, not Dark Reader or a screen reader.

Ask: *what is this tool's core purpose?* Match purpose to need.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# The Troubleshooter's Mindset

You arrive early to the lab and the Internet is down. Don't panic-click.

- Work from the **physical layer outward**: hardware first, software last.
- Confirm one thing at a time, then move to the next step.
- Only **contact your ISP** after you've ruled out everything on your side.

Level 3 tests whether you can put the steps **in the right order**.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# The Ordered Network Troubleshooting Workflow

Memorize this six-step sequence — it is the signature Level 3 question.

1. **Check the hardware** — cables secure, switches/routers powered on
2. **Use ipconfig** — is the PC getting a valid IP?
3. **Use ping or tracert** — can you reach the router, then the wider Internet?
4. **Perform a DNS check** — is the DNS server responding? try another
5. **Contact your ISP** — if everything on your side is clean
6. **Check virus & malware protection** — make sure security tools aren't the cause

Hardware → ipconfig → ping/tracert → DNS → ISP → virus/malware.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# Step 2 Up Close: ipconfig

At the **command prompt**, type `ipconfig`.

- If your IP address **starts with 169**, the computer is **not** getting a valid address from the router.
- Fix it: `ipconfig /release` then `ipconfig /renew` to request a fresh IP.
- `ipconfig` also shows your **Default Gateway** (your router's IP) and your **DNS server** — you'll need both in the next steps.

A `169.x.x.x` address is the giveaway that DHCP failed.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# Step 3 Up Close: ping & tracert

Use the **Default Gateway** address from ipconfig.

- `ping <gateway IP>` — does your **router** answer? If not, check the router.
- `ping 8.8.8.8` — the Google DNS server. A response means connectivity **all the way through your hardware**.
- No response? `tracert 8.8.8.8` shows **each hop** so you can see *where* the path breaks.

If everything responds, the problem is **software, not hardware.**

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# Steps 4–6: DNS, ISP, Security

- **DNS check** — Is the DNS server from ipconfig responding? Try a **different** DNS server (e.g., 8.8.8.8). DNS turns names like `google.com` into IP addresses.
- **Contact your ISP** — Only after your side is clean. They may be having an outage.
- **Virus & malware protection** — Confirm your security tools run correctly and haven't **flagged or blocked** something that's breaking your connection.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# Smartphone Troubleshooting

Your phone stops getting texts and won't place calls after you've been traveling.

**First step: power the phone off and back on.**

- Rebooting clears most phone problems, **especially after moving between cell towers**.
- Only *then* consider: reseat/replace the **SIM card**, then call **technical support**, and a **factory reset** as a last resort.

Cheapest, least destructive fix first — that's the ordering rule.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# Resolving a Customer's Problem (Ordered)

A distressed customer can't join her company's live broadcast. Order your response:

1. **Greet** her warmly; ask her to describe the problem
2. **Assure** her you'll help
3. **Ask questions** to verify she has the minimum **hardware/software**
4. If she **doesn't**, gently explain she can't join; point her to her supervisor
5. If she **does**, **reset** her connection and have her reboot & log in again
6. **Document** the call; mark resolved or **escalate**

Relationship first, diagnosis second, documentation last.

---

## Sub-Lesson 01c: Troubleshoot Technical Problems

# Before You Hand Off a Device

Selling your laptop to another person? Two must-do actions from the exam:

- **Deauthorize any software** (release product keys/licenses)
- **Format your hard drive** (wipe your data)

Full prep list: back up your data → find product keys / deauthorize software → format the drive → reinstall the OS → clean it up physically.

You do **not** remove the RAM or "flash the BIOS."

---

## Sub-Lesson 01d: Understand Software Concepts

# Windows System Information

Support asks for your processor, RAM, and OS version. Where do you look?

**Settings → About** (System → About).

- It's *not* "System Info," "Desktop → System Info," or "File → Info" — those are traps.
- **About** shows device name, **processor**, installed **RAM**, system type, and the **Windows edition/version**.

Gather this *before* you contact support so you can answer their questions fast.

---

## Sub-Lesson 01d: Understand Software Concepts

# The Ribbon

Word, Excel, and PowerPoint feel similar for one reason.

**The Ribbon** is the user interface — the strip of tabs and buttons across the top — that makes common features easy to use **across similar Microsoft Office applications**.

- Not the Task Bar (that's Windows), not "Panels," not an "Options Menu."
- Because the Ribbon is consistent, learning **Bold** in Word teaches you **Bold** in Excel.

---

## Sub-Lesson 01d: Understand Software Concepts

# Screen Resolution

**Resolution** = width × height in **pixels**. More pixels = sharper, more room.

| Resolution | Pixels across × down |
|---|---|
| **1920×1080** | highest of a common set |
| 1536×864 | |
| 1440×900 | |
| 1366×768 | lowest |

To find the **highest**, compare the numbers — **1920×1080** beats the others. (Higher resolutions exist; many people just don't set them.)

---

## Sub-Lesson 01d: Understand Software Concepts

# File-Size Units

Each unit is **1,000× the one before it** (the exam uses base-1,000).

| Unit | Equals |
|---|---|
| **KB** (kilobyte) | 1,000 bytes |
| **MB** (megabyte) | 1,000 KB |
| **GB** (gigabyte) | 1,000 MB |
| **TB** (terabyte) | 1,000 GB |
| **PB** (petabyte) | 1,000 TB |

So **4 PB > 8 TB > 32 GB > 128 MB.** Convert to the same unit before you compare.

---

## Sub-Lesson 01d: Understand Software Concepts

# Sound Settings for All Apps

You want **every** app to play at maximum volume — one global control.

**System → Sound → Advanced Sound Options.**

- Advanced Sound Options sets the **default volume used by all apps** (and lets you set per-app levels).
- Not "Apps," not "Video Playback," not "Device Properties" alone — those are narrower.

---

## Sub-Lesson 01d: Understand Software Concepts

# Software Versioning

**Versioning** = numbering different releases of a program.

Two real reasons it exists:

- **Programmers track changes** — know exactly what changed between releases.
- **Customers recognize updates** — spot that a newer version is available.

It is *not* about tracking sales, using less memory, or charging more — those are distractors.

---

## Sub-Lesson 01d: Understand Software Concepts

# Cloud Versions & Default Apps

**New cloud versions** — a saved change that the cloud records as a new version:
- **Editing a Google Doc** / **adding a comment**
- **Renaming a folder**, **uploading a new file**
- *Not* viewing, downloading, or copying.

**Default browser on a phone** — set in the **browser settings** (Android: Settings → Default apps; iPhone: Settings → the browser → Default Browser App). Not the App Store or Task Manager.

---

# What You Can Now Do

- **Evaluate** a device or software tool and defend the choice for a real need
- Run the **ordered troubleshooting workflow** with ipconfig, ping, and tracert
- Troubleshoot a **smartphone** and walk a customer through a fix in order
- Read **Windows system info**, use the **Ribbon**, compare **resolutions**
- Convert and compare **file-size units** from KB to PB

Next: prove it hands-on in the Walkthrough.

---

# You're Ready

Keep the Study Guide open, and let's go hands-on.

**IC3 Objectives covered: 1.1, 1.2, 1.3**
