# ספידסטר על שלט

[![License](https://img.shields.io/badge/license-MIT-3fb4bd)](LICENSE)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS%20%7C%20Web-1f2225)
![Version](https://img.shields.io/badge/version-1.0.0-d3a35f)
[![Play](https://img.shields.io/badge/play-rc--speedster.vercel.app-f26a21)](https://rc-speedster.vercel.app)

An AR remote-control car: point your phone at the floor, place the car, and drive it with an on-screen remote.

מכונית RC במציאות רבודה: פותחים בטלפון, מכוונים לרצפה, שמים את המכונית ונוסעים עם שלט על המסך.

- **מעקב מלא (WebXR)** ב-Chrome באנדרואיד עם Google Play Services for AR: הולכים סביב המכונית.
- **מצלמה רגילה** בכל טלפון אחר: עומדים במקום ומסובבים את הטלפון.
- **מגרש וירטואלי** בלי מצלמה, גם במחשב (חצים או WASD).

אתר סטטי, בלי build. `index.html` הוא המשחק, `car.json` הוא מודל המכונית, `three.min.js` הוא three.js r160 (MIT).
התמונה מהמצלמה נשארת במכשיר ולא נשלחת לשום מקום.
