# Lesson 01: Technology Basics
## Walkthrough
**IC3 Digital Literacy Level 1 — Medina County Career Center**

---

## What We're Doing

You are going to explore the actual computer in front of you and connect the vocabulary from the Study Guide to real parts, real settings, and real commands. This is not busywork — the IC3 exam shows you pictures of ports, asks you to name components, and makes you order troubleshooting steps. The fastest way to remember all of that is to find it on your own machine.

Work through each part in order. When you hit a reflection question, actually type your answer in the `YOUR ANSWER:` block before moving on. If you finish a part early, help the person next to you find the same thing on their machine.

You will need: the school desktop or laptop, and the Study Guide open in another window.

---

## Part 1 — Find Out What Your Machine Is Running

Every computer can tell you exactly what operating system and version it has. Let's find it.

**Guided steps (Windows):**
1. Click the **Start** button, then the **Settings** gear.
2. Go to **System**, then scroll down to **About**.
3. Read the **Edition**, **Version**, and **Device specifications**.

**Guided steps (Mac):**
1. Click the **Apple menu** in the top-left corner.
2. Choose **About This Mac**.
3. Read the macOS name and version number.

**What to notice:** The About page also lists your **Installed RAM** (memory) and your **Processor / chip** (the CPU). You are looking at two of the three core hardware parts right there in one window.

**Reflection:** What operating system and version is this computer running? Who makes that OS, and is it proprietary or open source?

```
YOUR ANSWER:

```

**Reflection:** How much RAM does the machine have, and what CPU does it use? Remember — RAM is memory, not storage.

```
YOUR ANSWER:

```

---

## Part 2 — Memory vs. Storage on Your Own Computer

The exam constantly tests whether you can tell **memory** from **storage**. Let's see both numbers.

**Guided steps (Windows):**
1. Open **File Explorer** and click **This PC** on the left.
2. Look at the drive under "Devices and drives" — it shows total size and free space. That is your **storage**.
3. Now press **Ctrl + Shift + Esc** to open **Task Manager**, click **Performance**, and select **Memory**. That number is your **RAM**.

**Guided steps (Mac):**
1. Apple menu → **About This Mac** shows **Memory** (RAM).
2. Click **Storage** (or **More Info → Storage**) to see your drive's capacity.

**What to notice:** Storage is usually a much bigger number (hundreds of GB or more) than memory (often 8 or 16 GB). Storage keeps your files with the power off; RAM is erased every time the machine shuts down.

**Reflection:** Write down your machine's RAM amount and its storage capacity. Which is bigger, and which one keeps your files when the computer is turned off?

```
YOUR ANSWER:

```

**Reflection:** A classmate says, "I need more memory so I can store more videos." Are they using the right word? What do they actually need?

```
YOUR ANSWER:

```

---

## Part 3 — Identify the Ports and Connectors

Look at the sides and back of your computer (or a lab reference board if you are on a locked-down machine). You are going to match physical ports to their names.

**Guided steps:**
1. Find the wide, flat rectangular port — that is standard **USB (Type-A)**. Note the plastic color inside if you can (white = 1.0, black = 2.0, blue = 3.0).
2. Find a small oval reversible port — that is **USB-C**.
3. Find a port that looks like a wide telephone jack — that is **RJ-45 (Ethernet)**.
4. Find a flat port that carries picture and sound to a TV or monitor — that is **HDMI**.
5. If the machine is older, look for a **VGA** port (trapezoid with pin holes, video only) and a round **3.5mm audio** jack.

**What to notice:** HDMI carries **both** video and audio in one cable. VGA carries video only. That difference is a common exam question.

**Reflection:** List every port you found on your machine and what each one is for. Which port would you use to connect this computer to a wired school network?

```
YOUR ANSWER:

```

**Reflection:** Your phone charger — what connector does it use (USB-C, Lightning, or Micro USB)? What does that tell you about the phone's maker?

```
YOUR ANSWER:

```

---

## Part 4 — Open a Command Prompt and Run ipconfig

Now the networking piece. You are going to run the same command the exam's troubleshooting question is built around.

**Guided steps (Windows):**
1. Click **Start**, type `cmd`, and press **Enter** to open the Command Prompt.
2. Type `ipconfig` and press **Enter**.
3. Find the line labeled **IPv4 Address** and the line labeled **Default Gateway**.

**Guided steps (Mac):**
1. Open **Terminal** (Applications → Utilities → Terminal).
2. Type `ifconfig` and press **Enter** (Mac's version of the command).

**What to notice:** Your **IPv4 Address** is this computer's address on the network. The **Default Gateway** is your router — the door your traffic goes through to reach the Internet. If an IPv4 address starts with **169**, the machine did **not** get a valid address from the router.

**Reflection:** What is this computer's IPv4 address, and what is the default gateway address? In one sentence, what is the default gateway's job?

```
YOUR ANSWER:

```

---

## Part 5 — Test the Connection with ping

Let's check whether the machine can actually reach the outside world.

**Guided steps:**
1. In the same Command Prompt / Terminal, type `ping 8.8.8.8` and press **Enter**. (`8.8.8.8` is Google's public DNS server.)
2. Watch for reply lines. Press **Ctrl + C** to stop it if it keeps going.
3. If you have permission, try `ping google.com` to see whether **DNS** turns the name into an address.

**What to notice:** If `ping 8.8.8.8` works but `ping google.com` fails, the network is fine but **DNS** — the service that translates names to addresses — is the problem. That is exactly the kind of clue the exam's troubleshooting order is teaching you to read.

**Reflection:** Put the six network troubleshooting steps in the correct order from memory, then check yourself against the Study Guide.

```
YOUR ANSWER:

```

---

## Part 6 — Explore the Interface and Browser

Last stop: the software you use every day.

**Guided steps (Windows):**
1. Look at the **Taskbar** at the bottom of the screen. Notice which programs are pinned and which are currently open.
2. Open your **web browser**, then open the three-dot menu (…) in the top-right and find **Settings → Privacy & Security**.
3. Open a **new Incognito / InPrivate window** and notice the message about what is *not* being saved.

**What to notice:** The Taskbar's whole job is to launch programs and show what is open. Private browsing keeps no history, cookies, or passwords for that session — useful on a shared lab computer.

**Reflection:** Name your browser and one search engine you use inside it. Explain, in your own words, why a browser is not the same thing as the Internet.

```
YOUR ANSWER:

```

---

## Completion Checklist

- [ ] I found this computer's operating system name, version, and maker on the About page.
- [ ] I recorded the machine's RAM (memory) and storage capacity and can explain the difference.
- [ ] I identified at least three physical ports on the machine by name.
- [ ] I ran `ipconfig` (or `ifconfig`) and located the IPv4 address and default gateway.
- [ ] I ran `ping 8.8.8.8` and can explain what a successful reply means.
- [ ] I can recite the six network troubleshooting steps in order.
- [ ] I opened a private browsing window and can explain what it does and does not save.
- [ ] I answered every `YOUR ANSWER:` reflection block above.
