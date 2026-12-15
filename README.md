# CipherOutreach · SMS Demo Builder

A lightweight, single-file web tool for demoing what the **CipherOutreach** SMS patient
experience looks like on a phone. Upload a script template, swap between templates per use
case, edit the script live, and present an animated iMessage-style thread.

> Live demo: enable GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root),
> then open `https://<your-username>.github.io/demo-builder-outreach/`.

## What it does

- **Realistic iOS SMS preview** — animated typing indicator, message bubbles, read receipts,
  and tappable scripted patient replies, all inside an iPhone frame you can present full-screen.
- **Template library** — import as many templates as you like and switch between them from a
  dropdown. Rename, duplicate, export, and delete them. Everything is saved in your browser.
- **Inline script editing** — edit bot messages and the patient's scripted reply for every step,
  reorder or add/remove steps, without touching a spreadsheet.
- **Tokens** — use `{patient}` and `{hospital}` anywhere in the script; they're replaced live and
  the hospital name shows as the SMS sender.

## Template format

Import a spreadsheet (`.xlsx` or `.csv`) with these columns:

| Step ID | Bot Message | Choice Text | Choice Next |
| ------- | ----------- | ----------- | ----------- |

- Rows that share a **Step ID** are grouped into one step.
- Each non-empty **Bot Message** becomes a texted bubble, sent in order.
- **Choice Text** is the patient's scripted reply for that step (shown as a tappable chip).
- **Choice Next** is the Step ID the thread advances to after the reply. Leave it blank to just
  advance to the next step in order; a step with no Choice Text is treated as a closing message.

A ready-to-edit **TCM (Transitional Care Management) outreach** script ships as the built-in
sample. Use the **Export** button to download the current template in this exact format as a
starting point for new ones.

## Voice Call Demo

A separate presenter page for **voice / IVR-style outreach** lives at
[`voice.html`](voice.html) (also via the **SMS | Voice** toggle in the sidebar). The phone
starts ringing; **Answer** plays a recorded outreach call.

No call recording is bundled by default. Use **Upload audio for this demo** in the Voice sidebar
to load an account-specific recording (MP3/M4A/WAV/etc.); uploads stay in that browser until
removed. SMS behavior is unchanged.

### Bundled outreach programs

Dropdown templates (conversational AI / natural-language patient replies):

- **TCM Outreach (Sample)** — inpatient / TCM post-discharge
- **Care Gaps / Cancer Screening**
- **Post Fall Episode** — National Heritage for the Blind SNF post-fall check-in
- **IP PDO - VMFHS** — Virginia Mason Franciscan Health stroke inpatient post-discharge
- **COPD Post-Discharge** — full longitudinal (Days 2, 9, 16, 23)
- **CHF Post-Discharge** — full longitudinal (Days 2, 7, 14, 21, 30)
- **GLP-1 Program Continuity** (hero demo; org name set via Hospital field)
- **Wellness Care Gap**
- **Pre-Visit Pellet/Weight Prep**
- **IBHH Program Enrollment** — Riverside Behavioral Health Integrated Behavioral Health enroll + wellness/meds check-in (from voice Outreach 1)
- **Westminster LTC Post-Discharge** — senior living / LTC series (24h, 48h, Day 7, Day 14) for meds, home health, PCP, and facility return vs hospital
- **Endoscopy Pre-Procedure Assessment** — GI clinic 5-question pre-visit screen (health history, sedation, medicines, bowel prep, help getting ready)
- **Appointment Reminder** — UnityPoint Health Grinnell Physical Therapy pre-care with three demo paths: Appointment Confirmation (SIU-style confirmation ack), Reschedule (callback + transportation barriers), and 1 Day Out reminder with visit instructions
- **Surgery Post-Discharge** — UnityPoint Health Grinnell surgery recovery check-in with feeling, instructions, meds, and follow-up escalations
- **Annual Wellness Visit** — Medicare Annual Wellness Visit (AI) Outreach 1, following the path where the patient asks for a morning callback to schedule
- **Molina Cancer Screening Care Gap** — health plan colorectal cancer screening care gap with conversational AI replies and four demo paths: Scheduling Help in English and Español (wants a colonoscopy, does not know who to call, morning scheduling callback), At-Home Test Kit (procedure-fear barrier, free kit request, food insecurity flag), and Kit Reminder (Day 14, walk-through callback)
- **Molina Medication Adherence** — health plan Lisinopril refill check-in with conversational AI replies that capture the refill barrier, adapted from Medication Adherence (Conversational) Outreach 1: Cost Barrier (affordability callback), Side Effects (clinical callback), Forgot to Refill (refill help callback), and Extra Supply (refill reminder)

Those three auto-set Patient = `Maria` and Hospital = `Beyond Health` (change Hospital for other prospects).  
COPD/CHF auto-set Patient = `Patti` and expose day pills to switch check-ins.  
Post Fall Episode auto-sets Hospital = `National Heritage for the Blind`.  
IP PDO - VMFHS auto-sets Hospital = `Virginia Mason Franciscan Health`.  
IBHH Program Enrollment auto-sets Patient = `Kenny` and Hospital = `Riverside Behavioral Health`.  
Westminster LTC Post-Discharge auto-sets Patient = `Michael` and Hospital = `Westminster Senior Living Community`.  
Endoscopy Pre-Procedure Assessment auto-sets Patient = `Linda` and Hospital = `Summit Gastroenterology`.  
Appointment Reminder auto-sets Patient = `Dorothy` and Hospital = `UnityPoint Health Grinnell` (day pills: Appointment Confirmation / Reschedule / 1 Day Out).  
Surgery Post-Discharge auto-sets Patient = `Harold` and Hospital = `UnityPoint Health Grinnell`.  
Annual Wellness Visit auto-sets Patient = `Kenny` and Hospital = `UnityPoint Health`.  
Molina Cancer Screening Care Gap auto-sets Patient = `Maria` and Hospital = `Molina Healthcare` (day pills: Scheduling Help (English) / Scheduling Help (Español) / At-Home Test Kit / Kit Reminder).  
Molina Medication Adherence auto-sets Patient = `Kenny` and Hospital = `Molina Healthcare` (day pills: Cost Barrier / Side Effects / Forgot to Refill / Extra Supply).  
Pack notes: [`demos/beyond-health/`](demos/beyond-health/).

**Important:** when adding a new use case, **add** a new dropdown entry. Do not remove or overwrite existing programs.

## Presenting

- **Advance** (button, the pulsing camera icon, or tapping a reply chip) steps the thread forward
  one message/reply at a time.
- **Restart** replays the thread from the top.
- **Present mode** (expand icon) hides the editor panel for a clean, phone-only view.

## Running locally

It's a static file — just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Tech

Plain HTML/CSS/JS. Tailwind, Font Awesome, and [SheetJS](https://sheetjs.com) (`xlsx`) are loaded
from CDNs; there is no build step and no backend. All data lives in `localStorage`.
