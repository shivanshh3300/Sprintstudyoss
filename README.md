# 📚 StudySprint — Smart Study Planner

> Turn daily study logs into clear charts, a weekly-goal progress bar and smart revision reminders.

| | |
|---|---|
| 🌐 **Live app** | https://sprintstudyyoss.vercel.app *(opens without login or password)* |
| 🎬 **Explanation video** | [▶ Watch the 2–3 minute video](https://drive.google.com/file/d/1273TRmOvMkAHg1bvV7BhawG2m1JGufDu/view?usp=drivesdk) |
| 🏆 **Built for** | IAIB 2026 — StudySprint problem statement |

StudySprint is built into **MY STUDY OS 2028**, an IPMAT preparation workspace (planner, syllabus tracker, practice arena, mocks, revision and AI mentor). The study tracker, dashboard and alerts work on their own — **no login, no sign-up and no server needed**. All data is saved in the browser and is still there after a refresh or reopening.

**Preparing for IPMAT** (Integrated Programme in Management Aptitude Test) demands balancing Quantitative Ability (QA), Verbal Ability (VA), and Logical Reasoning (LR) under intense time pressure. Most aspirants lag in two critical areas: consistent question practice and time management. StudySprint directly solves these gaps:

IPMAT Pain Point

**How StudySprint Solves It**

Lagging in Question Practice

Includes 1,000+ practice questions via smart chapter mixes and practice drills so students never run out of quality questions on weak chapters.

Poor Time Management

Features a persistent header Focus Stopwatch (00:00:00 Start) and a time-blocked Daily Planner to build exam-level speed, pacing, and daily discipline.

Unclear Syllabus Priority

Built-in IPMAT Syllabus & Chapter Mastery Tracker with topic weightages (Algebra, Number System, Percentages, Profit & Loss, Reading Comprehension) and completion toggles.

Repeated Mistakes

Combines Visual Test & Score Analytics (Correct, Incorrect, Unattempted, accuracy %) with a dedicated Mistake Notebook for targeted revision.


---

## 🎯 The problem

Students often do not know where their study time goes, which subjects get the least attention, or which subjects need more revision. StudySprint turns a quick daily log into feedback they can act on.

**Who it helps:** school and exam-prep students who want to balance subjects, stay consistent and hit a weekly study-hours goal.

## 🖼️ Screenshots

### Study dashboard
Last-7-day totals, sessions, daily average, study streak, weekly goal progress bar and the weakest subject.

![Study dashboard](screenshots/dashboard.png)

### Smart alerts and subject-wise performance
Subject-wise time and confidence, plus reminders that update automatically when the study log changes.

![Smart alerts](screenshots/smart-alerts.png)

### Saved study history (add, edit, delete, search, filter)
Newest first, with search, subject filter, from/to date range, Edit and Delete on every session.

![Study log](screenshots/study-log.png)

### Visual test and score analytics
![Analytics](screenshots/analytics.png)

### Daily planner
Today's study blocks — mark a block **Done** and it is logged as a study session automatically.

![Daily planner](screenshots/daily-planner.png)

### Syllabus and chapter mastery tracker
![Syllabus](screenshots/syllabus.png)

### Mistake notebook
![Mistake notebook](screenshots/mistake-notebook.png)

---

## ✅ Required features (F1–F6)

| # | Feature | How it works |
|---|---|---|
| **F1** | **Add an entry** | Form with **Date, Subject, Minutes studied, Confidence (1–5)**. Blank fields, zero / negative / decimal minutes, more than 24 hours in one day, future dates and impossible dates (e.g. 30 Feb) are rejected with a clear message next to the field. |
| **F2** | **Saved history** | All sessions are listed **newest first** and stored in the browser (`localStorage`), so they survive refresh and reopening. |
| **F3** | **Edit and delete** | Every session has **Edit** (pre-fills the form) and **Delete** (with Undo). Totals, charts, progress and alerts update immediately. |
| **F4** | **Filter / search** | Search box, **subject filter**, **from / to date range**, "Last 7 days" and "Clear filters". |
| **F5** | **Goal and dashboard** | Set a **weekly study-hours goal**. Dashboard shows hours in the last 7 days, sessions, daily average, streak, **per-subject chart**, **weakest subject** (lowest recorded confidence) and a **progress bar** towards the goal. |
| **F6** | **Smart alerts** | Recalculated on every change. See below. |

> **"This week"** always means the last 7 days: today plus the 6 days before it.

## 🔔 Smart alerts

- **"You haven't studied Science for 3 days. Time to revise it!"** — date-based inactivity alert for any neglected subject (3+ days). It disappears or changes to an "on track" message as soon as a recent session for that subject is added.
- **"You're 7 hours short of this week's target."** — remaining time is calculated from the current week's total against the goal.
- Low-confidence warning, no-study-today reminder, streak messages and a **suggested next session** based on your weakest subject.

## ⭐ Bonus features

- Study **streak** and revision reminders
- **Focus timer / stopwatch** in the header — finish a session, rate it, and it is logged automatically
- Daily planner with blocks that auto-log as study time
- Spaced **revision** queue, **mistake notebook**, syllabus and chapter mastery tracker
- **AI Study Mentor** that uses the student's own dashboard totals (study time, confidence, goal, streak) for suggestions
- **Export CSV**, fictional **Load sample data** button, and dark / light theme

## 🚀 Try it in 30 seconds

1. Open the live app.
2. Go to **Daily Planner & Study Log → Study log & history** and tap **Load sample data** (fictional data only).
3. Open the **Study Dashboard** — see the Science reminder, the subject chart and the goal progress bar.
4. Log a Science session for today — the alert changes to "on track".
5. Change the weekly goal — the progress bar and the "short of target" message update.
6. Edit or delete a session — everything updates instantly.
7. Refresh the page — your data is still there.

## 📱 Works on laptop and phone

Responsive from 320 px phones to wide desktops, with no horizontal scrolling, large touch targets, 16 px inputs on phones, visible keyboard focus and dark / light themes.

## 🧰 Tools, libraries and AI used

**AI tools**
- **(Gemini)** — helped test and polish the app and write 
- **ChatGPT (OpenAI)** — helped in earlier development of the studyos also in many errors

**Libraries and services**
- HTML, CSS, JavaScript (ES modules) — no framework and no build step
- **Tailwind CSS** (CDN)
- **Font Awesome 6.5.1** (icons)
- **Google Fonts** — Inter and JetBrains Mono
- **Firebase Web SDK 11.6.1** — *optional* cloud sync; the app works fully without signing in
- **Vercel** — hosting and the serverless AI endpoint
- **Browser `localStorage`** — saves all study data
- **Playwright / Chromium** — automated browser testing during development
- **GitHub** — source control

No separate app builder was used.

## 🔒 Privacy and secrets

- **All data in the app is sample / fictional.** No real personal details are needed.
- Study data stays in the user's browser. "Sign in" is optional and only used for extra Study OS cloud features — StudySprint never requires it.
- No passwords or API keys are stored in this repository. The Gemini key lives only in Vercel environment variables. `firebase-config.js` contains a public Firebase **web** configuration (public by design; access is controlled by `firestore.rules`).

## 🗂️ Project files

```
index.html              The whole app (UI + logic)
firebase-config.js      Public Firebase web config (optional sync)
firestore.rules         Firestore security rules
api/ai/generate.js      Vercel serverless AI endpoint (key from env vars)
service-worker.js       Offline caching (PWA)
manifest.webmanifest    Installable app manifest
icons/                  App icons
screenshots/            Screenshots used in this README
```

## 💻 Run locally

Open `index.html` in a browser, or run `npx serve .` and open the address it prints. Deploy by importing the repository into Vercel.

## 🔮 What I would add next

Weekly email/phone reminders, per-subject weekly goals, a calendar heatmap of study days and shareable progress reports.
