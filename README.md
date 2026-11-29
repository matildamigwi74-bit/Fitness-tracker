<p align="center"><img src="assets/banner.svg" alt="Study & Flourish" width="100%"></p>

<p align="center">
![PWA](https://img.shields.io/badge/PWA-offline--first-284c3e) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e) ![storage](https://img.shields.io/badge/storage-on--device_only-6b7785) ![agent](https://img.shields.io/badge/agent-in_progress-e2a18a)
</p>

> **Can a study app make you learn more, not just log more?** Study & Flourish combines the Pomodoro technique for focus, the Feynman technique for understanding, and spaced review so topics come back before you forget them.

<p align="center"><img src="assets/screens.png" alt="Today, Focus, Feynman and Study agent screens" width="100%"></p>

## Highlights

- **Pomodoro timer** with 25/5/15 defaults, a long break every 4 rounds, a chime, and timing that survives switching apps. Every pomodoro is logged against a subject and topic
- **Feynman notebook** in four steps: name the concept, teach it to a 12-year-old, find the gaps, simplify with an analogy
- **Explanation coach:** scores clarity on your device (sentence length, reading ease, jargon, acronyms, hand-wavy words, missing examples or "because")
- **Spaced review:** each confidence rating (1–5) sets the next review date, so weak topics come back tomorrow and strong ones later
- **Data management:** subjects, topics, deadlines and exams, focus history charts, mastery per subject, JSON backup and CSV export of sessions
- **Study agent (in progress):** rule-based insights today, plus a one-click "agent brief" you can paste into any AI chat for a 3-day plan

## How it works

```mermaid
flowchart LR
  A[Subjects & topics] --> B[Pomodoro<br/>25 min focus]
  B --> C[Session log]
  A --> D[Feynman notebook<br/>explain · find gaps · simplify]
  D --> E{Confidence 1–5}
  E --> F[Spaced review queue]
  F --> D
  C --> G[Progress & mastery]
  E --> G
  C --> H[Study agent<br/>in progress]
  D --> H
  F --> H
```

## Agent roadmap

| Stage | Capability | Status |
| --- | --- | --- |
| 0 | Rule-based insights: neglected subjects, weakest topics, due reviews, late-night sessions | ✅ shipped |
| 0 | Agent brief: export a study summary to paste into an AI chat | ✅ shipped |
| 1 | Feynman tutor: an LLM plays a curious 12-year-old and asks follow-up questions | planned |
| 2 | Daily planner: proposes tomorrow's pomodoros from deadlines, reviews and history | planned |
| 3 | Retrieval quizzes generated from your own notes, scored back into the schedule | planned |
| 4 | Weekly reflection and focus guard | planned |

Design principle: data stays in the browser. The agent will use read-only tool calls on your sessions and topics, and it can only suggest changes that you accept.

## Run it

```bash
git clone https://github.com/matildamigwi74-bit/Fitness-tracker.git
cd Fitness-tracker
python -m http.server 8000
# open http://localhost:8000
```

To install it on a phone, serve it over HTTPS (for example with GitHub Pages: Settings → Pages → Deploy from branch `main`), open it once, then use **Add to Home screen**. The service worker caches it for offline use.

## Privacy

Everything is stored in your browser's localStorage on that device. There is no account, server or sync. Export a JSON backup regularly, because the browser or OS can clear site data.

<sub>Previously "Fit & Flourish", a fitness and grocery tracker. That version is in the git history.</sub>
