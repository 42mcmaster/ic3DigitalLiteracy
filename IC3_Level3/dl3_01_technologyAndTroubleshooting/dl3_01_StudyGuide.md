# Lesson 01: Technology & Troubleshooting
## Study Guide
**IC3 Digital Literacy Level 3 — Medina County Career Center**

---

This is your reference for everything in Lesson 01 at the Level 3 (**evaluation**) tier. Read it once all the way through, then keep it open while you work the walkthrough and the tasks. Level 3 questions are not "What is a router?" — they are "The lab Internet is down; put the six troubleshooting steps in order," or "Which device should this client buy, and why is the cheaper option wrong?" You are being tested on **judgment**: evaluating hardware and software against a real need, resolving problems in a professional order, and understanding the software concepts a working IT person carries in their head. Every term and every move the IC3 Level 3 exam tests in this domain is defined below, with comparison tables, the ordered troubleshooting workflow, a file-size chart, and worked scenarios. If you can explain each item in the VOCABULARY section in your own words, you're ready for the quiz.

---

## 1. Evaluate Software and Hardware Devices (Objective 1.1)

At Level 3 you don't just identify a device — you **evaluate** whether it fits a specific requirement, and you defend the choice.

### 1.1 Matching a device to a need

The signature question gives you needs and devices and asks you to pair them. The logic is always the same: match the **weight of the job** to the **power of the device**, and match **where the job happens** to the **portability of the device**.

| The requirement | Best device | Why |
|---|---|---|
| Check email, send messages, and receive **voice calls without Wi-Fi** | **Smartphone** | Only device with a cellular radio for calls/texts anywhere |
| **Portable** for classroom use, note taking, cloud access, runs most office apps | **Tablet** or **notebook** | Light and mobile; enough power for everyday apps |
| **Merge and edit large videos** for a client's website | **Desktop computer** | Most processing power, memory, and storage for heavy media |

### 1.2 The trade-off table (learn this cold)

| Device | Processing power | Portability | Cellular (no Wi-Fi) | Best at |
|---|---|---|---|---|
| **Desktop** | Highest | None | No | Video editing, large files, heavy multitasking |
| **Notebook / Laptop** | High | Good | No | Office work anywhere, cloud, classroom |
| **Tablet** | Medium | Excellent | Some models | Notes, reading, light apps, browsing |
| **Smartphone** | Low–Medium | Best | **Yes** | Calls, texts, email on the go |

### 1.3 "Does this device meet the requirement?" (Yes/No judgment)

The exam also asks you to *judge a claim* Yes or No:

- "A **smartphone** can check email, send messages, and take voice calls **without Wi-Fi**." → **Yes** (it has a cellular radio).
- "A **tablet** is sufficient to merge and edit large client videos." → **No.** A tablet lacks the **memory and processor speed**; you generally want a **desktop** for that.
- "A **notebook** is portable for class, supports the cloud, and runs most office apps." → **Yes.**

**The classic trap:** assuming a tablet can do heavy video editing. It cannot. When the job says "large videos," the answer is a **desktop**.

### 1.4 Evaluating software: suites vs. specialized tools

A **software suite** bundles related programs (Microsoft Office = Word + Excel + PowerPoint). A **specialized tool** is built for one job. Evaluating software means asking, *what is this tool's core purpose?* and matching it to the need.

| The need | Correct software | Why the others are wrong |
|---|---|---|
| Produce a **webcast** (live stream a field trip) | **Zoom** | PowerPoint = slides; Chrome = browser; InDesign = layout |
| Capture/edit **video, audio, and images** | **Adobe Creative Suite** | Office/Docs/iWork are business-productivity suites |
| Build **spreadsheets, charts, business graphics** | **Google Sheets / Microsoft Excel** | Illustrator/Affinity = art; QuickBooks = accounting |
| Quick **organizational chart** (hierarchy) | **Microsoft PowerPoint** (SmartArt) | Excel/QuickBooks/Illustrator aren't diagram tools |
| Compose a **flowchart** | **Microsoft Visio** / **SmartDraw** | Both are diagramming tools; SmartDraw is freeware |
| Auto-translate a foreign-language web page in Chrome | **Google Translate** extension | Dark Reader = theme; Screencastify = recording |

**SmartArt** is a PowerPoint feature offering ready-made diagrams: processes, lists, cycles, matrices, pyramids, and **hierarchical** charts — perfect for org charts.

---

## 2. Identify, Troubleshoot, and Resolve Technical Problems (Objective 1.2)

This is the heart of Level 3: fixing things in a **professional, ordered** way, with assistance when needed.

### 2.1 The troubleshooter's mindset

- Work from the **physical outward**: hardware first, software last.
- Check the **cheapest, most likely** cause before the expensive, unlikely one.
- Verify **one thing at a time**, then move on.
- **Contact outside help (the ISP) late** — only after your own side is proven clean.

### 2.2 The ordered network-troubleshooting workflow (THE signature question)

You arrive at the lab early and can't reach the Internet. Place the steps in order:

| Step | Action | What you actually do |
|---|---|---|
| **1** | **Check the hardware** | Make sure everything is connected, cables secure, switches/routers powered on and working |
| **2** | **Use ipconfig** | At the command prompt, type `ipconfig`. If the IP **starts with 169**, the PC isn't getting a valid IP from the router — try `ipconfig /release` then `ipconfig /renew` |
| **3** | **Use ping or tracert** | Ping the **Default Gateway** (your router). Then `ping 8.8.8.8` (Google DNS). If no reply, `tracert 8.8.8.8` shows each **hop** so you can see where it breaks. If everything responds, the problem is **software, not hardware** |
| **4** | **Perform a DNS check** | Make sure the DNS server from ipconfig is responding; try a **different** DNS server |
| **5** | **Contact your ISP** | If all the above are clean, ask your **Internet Service Provider** if they have an outage |
| **6** | **Check virus & malware protection** | Confirm security tools run correctly and haven't flagged/blocked something that's breaking the connection |

**Memory line:** **Hardware → ipconfig → ping/tracert → DNS → ISP → virus/malware.**

### 2.3 The command-line tools, up close

| Command | What it does | Key detail |
|---|---|---|
| **`ipconfig`** | Shows your IP address, **Default Gateway** (router), and **DNS server** | An address that **starts with 169** = no valid IP from DHCP |
| **`ipconfig /release`** then **`/renew`** | Drops the current IP and requests a new one from the router | Fixes many "169" / no-address problems |
| **`ping <IP>`** | Sends a test packet; a reply proves you can reach that device | `ping 8.8.8.8` tests the path to the wider Internet |
| **`tracert <IP>`** | Shows every **hop** between you and the target | Reveals *where* along the path the failure happens |

**Default Gateway** = the IP address of your router. **8.8.8.8** = Google's public DNS server, a reliable target to test outbound connectivity.

### 2.4 DNS in one paragraph

**DNS (Domain Name System)** translates human names (`google.com`) into IP addresses (`142.250.x.x`). If you can **ping 8.8.8.8** (a number) but websites won't load **by name**, DNS is the suspect — that's why the DNS check is its own step. The fix is often to switch to a different DNS server.

### 2.5 Smartphone troubleshooting

Your phone stops getting texts and won't place calls, especially after traveling.

| Order | Action | Notes |
|---|---|---|
| **1st** | **Power the phone off and back on** | Clears most phone problems, **especially after moving between cell towers** |
| 2nd | **Reseat/replace the SIM card** | If you have a removable SIM |
| 3rd | **Call technical support** | When self-service fails |
| Last | **Factory reset** | Erases everything — last resort |

Same rule as the network: **cheapest, least destructive fix first.**

### 2.6 Resolving a customer's problem (ordered, with assistance)

You work a support line. A distressed customer can't join a live broadcast. The correct order:

1. **Greet** the customer in a friendly tone; ask her to **describe the problem**.
2. **Assure** her that you will help.
3. **Ask questions** to verify she has the **minimum hardware and software** for the video conference.
4. If she **does not**, gently inform her she can't participate; encourage her to talk to her **company supervisor**.
5. If she **does**, **reset her connection** and instruct her to **reboot and log in again**.
6. **Document** the call (problem, possible solutions, actions taken); mark it **resolved** or **escalate** it.

Notice the shape: **build rapport → diagnose → act → document.**

### 2.7 Preparing a device to hand off

Before selling a laptop to another person, the two exam-tested must-do actions are:

- **Deauthorize any software** (release product keys/licenses so the new owner — and you — aren't locked out).
- **Format the hard drive** (wipe your personal data).

Full recommended list: **back up your data → find product keys / deauthorize software → format the hard drive → reinstall the operating system → physically clean it up.** You do **not** remove the RAM or "flash the BIOS."

---

## 3. Understand Selected Software Concepts (Objective 1.3)

The facts a working IT person is expected to know cold.

### 3.1 Windows system information

When you contact support you must gather your **device name, processor, RAM, and OS version** first. On Windows this lives at:

**Settings → About** (i.e., **System → About**).

Distractors to reject: "Settings → System Info," "Desktop → System Info," and "File → Info." The right answer is **About**.

### 3.2 The Ribbon

**The Ribbon** is the strip of tabs and buttons across the top of Microsoft Office apps. It is the **user interface that makes it easy to use common features across similar Office applications** (Word, Excel, PowerPoint). Because it's consistent, a skill learned in one app transfers to the others. It is **not** the Task Bar (that's Windows), "Panels," or an "Options Menu."

### 3.3 Screen resolution

**Resolution** is measured in **pixels**, width × height. More pixels = a sharper image and more screen real estate. To find the **highest** resolution, compare the numbers:

| Resolution | Rank |
|---|---|
| **1920×1080** | **Highest** of the common set |
| 1536×864 | |
| 1440×900 | |
| 1366×768 | Lowest |

Higher resolutions than 1920×1080 exist, but many users don't set their displays that high.

### 3.4 File-size units (base-1,000 on the exam)

Each unit is **1,000×** the one before it:

| Unit | Abbrev. | Equals | Rough real-world example |
|---|---|---|---|
| Kilobyte | **KB** | 1,000 bytes | A short text file |
| Megabyte | **MB** | 1,000 KB | A high-res photo or a song |
| Gigabyte | **GB** | 1,000 MB | A movie |
| Terabyte | **TB** | 1,000 GB | A large hard drive |
| Petabyte | **PB** | 1,000 TB | A data center's worth of storage |

**To compare sizes, convert everything to the same unit.** Example: which is largest — 32 GB, 8 TB, 128 MB, or 4 PB? Convert: 4 PB = 4,000 TB, which dwarfs 8 TB, 32 GB, and 128 MB. **4 PB is the largest.**

### 3.5 Sound settings for all apps

To set the **default audio volume used by all apps** (one global control), go to **System → Sound → Advanced Sound Options**. This is broader than "Apps," "Video Playback," or a single "Device Properties" page — Advanced Sound Options governs volume across all apps and lets you set per-app levels.

### 3.6 Software versioning

**Software versioning** is numbering different releases of a program. The two exam-tested reasons:

- **Allows programmers to track changes** — know exactly what changed between releases.
- **Enables customers to recognize updated versions** — spot that a newer release is out.

Wrong answers (distractors): tracking **sales**, using **less memory**, or letting retailers **charge more**.

### 3.7 Cloud versions & default apps

**Actions that create a new cloud version** (the cloud records a saved change as a new version):

- **Editing a Google Doc** or **adding a comment** to it
- **Renaming a folder**
- **Uploading a new file**

Actions that do **not** create a new version: **viewing** a folder, **downloading** a file, or **copying** a folder.

**Setting the default browser on a smartphone** happens in the **browser settings** — Android: Settings → Default apps → choose the browser; iPhone: Settings → the browser → **Default Browser App**. Not the App Store, Task Manager, or Email Settings.

### 3.8 Licensing that costs nothing (bonus concept)

Two licensing types that typically allow use for **no cost**: **Creative Commons** and **Public Domain**. (Creative Commons does **not** license computer **software** — it recommends free/open-source software licenses instead.)

---

## 4. Putting It Together — Worked Scenarios

**Scenario A — "Which device should this client buy?"** A freelancer needs to merge and edit large client videos. Recommend a **desktop** — the only device with the processing power, memory, and storage for heavy media. A tablet would choke; a smartphone is out of the question.

**Scenario B — "The lab Internet is down."** Work the order: **check the hardware**, run **ipconfig** (a **169** address means release/renew), **ping** the gateway then **8.8.8.8** (use **tracert** if it fails), do a **DNS check**, then **contact the ISP**, and finally **check virus/malware protection**. Never call the ISP first.

**Scenario C — "I can ping 8.8.8.8 but no website loads by name."** Connectivity is fine; **DNS** is broken. Do the **DNS check** and try a different DNS server.

**Scenario D — "My phone won't text or call after a road trip."** **Power it off and back on** first — a reboot clears most issues, especially after switching cell towers. SIM, support, and factory reset come later.

**Scenario E — "Support wants my specs."** Read them from **Settings → About**: processor, RAM, OS version — gathered *before* you call so you can answer quickly.

**Scenario F — "Which is bigger, 8 TB or 4 PB?"** Convert: **4 PB = 4,000 TB**, so 4 PB is far larger. Always convert to one unit before comparing.

**Scenario G — "I want every app at max volume."** Go to **System → Sound → Advanced Sound Options** — the one place that sets the default volume for all apps.

**Scenario H — "I'm selling my laptop."** **Deauthorize your software** and **format the hard drive** (after backing up), then reinstall the OS. Don't pull the RAM.

---

## 5. Common Exam Traps (Quick Reference)

Level 3 distractors are always *plausible*. These are the ones that catch students most often — read the "Trap" column, then the "Truth" column.

| Topic | The trap answer | The truth |
|---|---|---|
| Device for video editing | "A tablet is enough" | A tablet lacks processor speed/memory — use a **desktop** |
| Webcast tool | PowerPoint (it's presentation software) | **Zoom** streams live; PowerPoint only makes slides |
| Business graphics | Illustrator / Affinity (they're "graphics") | **Excel / Google Sheets** make data charts; Illustrator is for art |
| First troubleshooting step | "Contact your ISP" | **Check the hardware** first; ISP is a late step |
| ipconfig 169 address | "The connection is fine" | It means **no valid IP** — run release then renew |
| Names won't resolve | "It's the hardware" | If numbers ping, it's **DNS** |
| Smartphone won't call | "Factory reset it" | **Power off and back on** first; reset is last resort |
| Selling a laptop | "Remove the RAM" / "Flash the BIOS" | **Deauthorize software** and **format the drive** |
| Windows system info | "System Info" / "File → Info" | **Settings → About** |
| Consistent Office UI | Task Bar / Options Menu | **The Ribbon** |
| Highest resolution | 1536×864 (biggest second number) | **1920×1080** — compare total pixels |
| File-size multiplier | "1024×" or "100×" | The exam uses **1,000×** per step |
| All-app volume | "Apps" / "Video Playback" | **System → Sound → Advanced Sound Options** |
| Software versioning | "Track sales" / "Charge more" | **Track changes** & **recognize updates** |
| Default browser on a phone | App Store / Task Manager | **Browser settings** |

### 5.1 How to reason through any Level 3 device/software question

1. **Name the need in plain words** — what is the job, and where does it happen?
2. **Name each option's core purpose** — what was this tool/device *built* for?
3. **Eliminate mismatches** — cross off anything whose purpose doesn't fit the need.
4. **Pick the survivor and defend it in one sentence** — that sentence is what the exam is really testing.

### 5.2 How to reason through any ordering question

1. **Find the cheapest / most physical / most likely cause** — it goes first.
2. **Find the slowest / most destructive / out-of-your-control action** — it goes last.
3. **Fill the middle by escalation** — each step should be a little more effort than the one before it.

This single pattern solves the network workflow, the smartphone fixes, *and* the customer-support order.

---

## VOCABULARY

- **Adobe Creative Suite** — A software suite specialized for capturing and editing video, audio, and images.
- **Default Gateway** — The IP address of your router; the target you ping first to test local hardware.
- **Deauthorize software** — Releasing a program's product key/license before handing a device to someone else.
- **Desktop computer** — The most powerful common device (processing, memory, storage); best for heavy tasks like large video editing.
- **DNS (Domain Name System)** — The system that translates human-readable names (google.com) into IP addresses; check it when numbers ping but names don't resolve.
- **DNS check** — Troubleshooting step 4: confirm the DNS server responds; try a different one if it doesn't.
- **File-size units (KB, MB, GB, TB, PB)** — Storage units where each is 1,000× the previous; convert to one unit to compare.
- **Format (hard drive)** — Wiping a drive's data; done before selling/handing off a computer.
- **ipconfig** — A command that shows your IP address, Default Gateway, and DNS server; a 169 address signals no valid IP.
- **ipconfig /release and /renew** — Commands that drop and re-request an IP address from the router.
- **ISP (Internet Service Provider)** — The company that provides your Internet; contacted late in troubleshooting, only after your side is clean.
- **Notebook / Laptop** — A portable computer with enough power for office apps, cloud access, and classroom use.
- **Petabyte (PB)** — 1,000 terabytes; the largest unit in this lesson's chart.
- **ping** — A command that tests whether you can reach a device or server (e.g., ping 8.8.8.8 tests outbound connectivity).
- **Pixel** — The tiny dot that makes up a screen image; resolution counts pixels (width × height).
- **Reboot (power cycle)** — Turning a device off and back on; the correct first step for most smartphone problems, especially after switching cell towers.
- **The Ribbon** — The Microsoft Office user interface (tabs and buttons across the top) that makes common features consistent across Word, Excel, and PowerPoint.
- **Screen resolution** — The pixel dimensions of a display (e.g., 1920×1080); more pixels = sharper, more room.
- **Settings → About** — The Windows location for device and system information: processor, RAM, and OS version.
- **SmartArt** — A PowerPoint feature for ready-made diagrams (processes, cycles, hierarchies) — the quick way to make an organizational chart.
- **Smartphone** — The most portable device; the only common device with a cellular radio for calls/texts without Wi-Fi.
- **SmartDraw** — Freeware diagramming tool used to compose flowcharts.
- **Advanced Sound Options** — The Windows setting (System → Sound) that controls the default volume used by all apps.
- **Software suite** — A bundle of related programs (e.g., Microsoft Office); contrast with a specialized single-purpose tool.
- **Software versioning** — Numbering releases of a program so programmers can track changes and customers can recognize updates.
- **Tablet** — A portable touch device good for notes, cloud, and light office apps — but not powerful enough for large video editing.
- **tracert** — A command that shows each hop between you and a target, revealing where a connection fails.
- **Troubleshooting workflow** — The ordered sequence: check hardware → ipconfig → ping/tracert → DNS check → contact ISP → check virus/malware protection.
- **Microsoft Visio** — A specialized diagramming application used to compose flowcharts.
- **Webcast** — A live video broadcast over the Internet; Zoom is a tool for producing one.
- **Zoom** — A web-based video conferencing tool appropriate for producing a webcast.

---

## IC3 OBJECTIVES COVERED

- **1.1 — Evaluate software and hardware devices** (matching devices to needs — desktop/tablet/notebook/smartphone trade-offs; judging whether a device meets a requirement; software suites vs. specialized tools; picking the right tool for webcasts, media editing, business graphics, org charts, and flowcharts; browser extensions like Google Translate)
- **1.2 — Identify, troubleshoot, and resolve technical problems with assistance** (the ordered network-troubleshooting workflow; ipconfig, ping, tracert, and the 169-address/release-renew fix; DNS troubleshooting; smartphone troubleshooting with power-cycle first; ordered customer-support resolution; preparing a device for hand-off by deauthorizing software and formatting the drive)
- **1.3 — Understand selected software concepts** (Windows system info at Settings → About; the Ribbon; screen resolution in pixels; file-size units KB→MB→GB→TB→PB; Advanced Sound Options for all-app volume; software versioning; cloud versioning and setting a smartphone's default browser)
