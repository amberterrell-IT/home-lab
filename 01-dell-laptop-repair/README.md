# 01: Dell Inspiron 13-7378 Repair

**Status:** 🟡 Diagnosed, replacement parts pending
**Type:** Hardware troubleshooting / end-user support

## 📞 The ticket
**User report:** "The laptop won't load Windows."
**Device:** Dell Inspiron 13-7378 2-in-1 (BIOS 1.36.0)
**User needs:** Web browsing, ChatGPT, Microsoft 365

## 🔍 Diagnosis

### Step 1: Observe the symptoms
- Boot attempt went into a **Windows "Preparing Automatic Repair" loop**
- Previous diagnostics made a loud beeping sound and reported a drive error

### Step 2: Identify the hardware (F12 boot menu)
- Boot drive listed as **SK hynix SC308 SATA 256GB**. This told me the drive is an **M.2 SATA SSD**, not a spinning HDD and not NVMe, which matters when ordering a replacement.

### Step 3: Run Dell ePSA pre-boot diagnostics
| Component | Result | Error code | Meaning |
|-----------|--------|-----------|---------|
| Hard Drive 0 | ❌ Fail | 2000-0145 (val. 87613) | Drive self-test did not complete, so the drive is failing |
| Primary Battery | ❌ Fail | 2000-0131 (val. 78781) | Battery not detected |
| Memory (~12GB) | ✅ Pass | | No errors |
| Processor, video, fan, display, USB | ✅ Pass | | Healthy |

**Additional clue:** the system clock had reset to **01/01/2009**, which points to a complete loss of power (main and/or CMOS coin-cell battery).

### Step 4: Physical inspection
- Removed the bottom panel and **disconnected the main battery first** (safety)
- Identified the internal components (see labeled photo)
- Main battery (Dell type **WDX0R, 42Wh**) appeared **possibly swollen**. I treated it as a safety hazard: no pressure or puncturing, no charging, and planned for proper recycling.

## 🩺 Root cause
1. **Failing SSD** → Windows boot files can't load → Automatic Repair loop
2. **Dead / possibly swollen battery** → not detected; laptop only runs on AC power

## 🔧 Fix plan
| Part | Spec | Why |
|------|------|-----|
| SSD | 256GB **M.2 2280 SATA** | Matches the original drive's form factor and interface |
| Battery | Dell **WDX0R** 42Wh 3-cell | Matches the original part number |

**OS decision:** The CPU is a 7th-gen Intel, which Windows 11 doesn't officially support, and Windows 10 no longer receives security updates. Options: ChromeOS Flex (if web-based M365 is enough) or Windows 11 (if desktop Office apps are needed). The choice is based on the user's needs.

## 📸 Evidence
*Service tag, drive serial number, and support QR codes are redacted in all screenshots.*

**ePSA results summary (red marks on Hard Drive and Primary Battery)**
![ePSA summary](epsa-summary.jpg)

**Labeled internal components**
![Labeled internals](labeled-internals.jpg)

**ePSA drive failure (2000-0145)**
![Drive error](epsa-drive-error.jpg)

**ePSA battery failure (2000-0131)**
![Battery error](epsa-battery-error.jpg)

## 💡 What I learned
- "Hard drive" is often used loosely. **Check the actual type** (HDD vs SSD, SATA vs NVMe) before buying parts.
- **Diagnose before spending.** Running diagnostics showed two separate problems, not one.
- Always **disconnect the battery** before working inside a laptop.
- A swollen lithium battery is a **safety issue**, not just a broken part.
- Small details (like a reset clock) are clues.
- Ask about the **user's needs** before choosing a solution.
- **Redact identifiers** (service tags, serial numbers, QR codes) before posting screenshots publicly. They can be tied back to a device and its owner.

## ✅ Next steps
- [ ] Order parts
- [ ] Install SSD and battery
- [ ] Install OS and verify
- [ ] Recycle the old battery safely
- [ ] Hand off to user and confirm everything works
