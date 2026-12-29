# Kullum Foundation v3

Kullum is an installable, mobile-first study workspace with a Midnight Sapphire / Electric Blue palette and a glossy Liquid Glass interface.

## Included
- Welcome screen and dashboard
- Floating glass-capsule navigation (Home, Planner, Focus, More)
- Personal weekly timetable
- Subject and syllabus topic tracker
- Pomodoro focus timer with a full-screen focus-only lock; break sessions do not lock navigation
- CBT question bank with **manual question creation** and **CSV/JSON/TXT upload**
- Timed CBT sessions, answer selection, scoring, and explanations/review
- Notes, flashcards, mistake notebook, mock-practice history
- GPA and CGPA calculator (4.0 and 5.0 scales)
- Exam countdown, resources, analytics, profile photo, themes, and About page
- Local JSON backup export and restore
- PWA manifest, service worker, and app icons

## Run locally
Open `index.html` in a browser. For installability and service-worker/offline behaviour, deploy the folder to a static HTTPS host (for example GitHub Pages), then use the browser's **Install app / Add to Home Screen** option.

## CBT question-bank formats

### CSV
Use these exact column names (case-insensitive):

`subject,question,optionA,optionB,optionC,optionD,answer,explanation`

`answer` should be A, B, C, or D. A starter CSV template can also be downloaded from the CBT screen.

### JSON
Either a JSON array or an object with a `questions` array. Each question should look like:

```json
{
  "subject": "Biology",
  "question": "Which organelle is the main site of aerobic ATP production?",
  "options": ["Nucleus", "Mitochondrion", "Ribosome", "Golgi body"],
  "answer": 1,
  "explanation": "Mitochondria are the main site of aerobic ATP production."
}
```

For JSON, `answer` is zero-based (0=A, 1=B, 2=C, 3=D). CSV accepts A-D.

## Important limitations
- This is a front-end foundation. Profile details and learning data are stored locally in the browser on the current device; there is no live account server, cloud sync, or multi-device authentication yet.
- Browser notifications and background alarms are not guaranteed. Timetable reminders should not be treated as a reliable alarm until a native/backend reminder service is added.
- PDF syllabus extraction and AI/community services are not connected in this foundation. Review imported study content against the official source before relying on it.
- Export a backup before clearing browser data or changing devices.
