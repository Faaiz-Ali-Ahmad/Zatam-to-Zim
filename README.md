<div align="center">

# 🕉️ Zatam to Zim: Learn Sanskrit Through Games

**A browser arcade of educational games that make learning Sanskrit fun.**

### [▶ Play now](https://zatam-to-zim.vercel.app)

[![CodeQL](https://github.com/Faaiz-Ali-Ahmad/Zatam-to-Zim/actions/workflows/codeql.yml/badge.svg)](https://github.com/Faaiz-Ali-Ahmad/Zatam-to-Zim/actions/workflows/codeql.yml)
![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel)

</div>

## 🎮 Games
| Game | Type | What you learn |
|---|---|---|
| **Classic 15 Puzzle** | Puzzle | Logic and ordering |
| **Rock, Paper, Scissors** | Word game | Sanskrit vocabulary while you play |
| **Snakes & Ladders** | Board game | Sanskrit numbers, with audio for every square |
| **Memory Match** | Memory | Sanskrit letters (क ख ग …) |
| **Tic Tac Toe** | Board game | Strategy and thinking ahead |

Plus a **leaderboard** with **Firebase Authentication**, so players can sign in and compete.

## 🗂️ Structure
```
HomePage.html          # game library (served at /)
Leaderboard.html       # scores, with Firebase Auth
About.html, Contact.html, Resources.html
Games/
├── Puzzles/C15Puzzle.html
└── Snake and Ladder/  # board game + audio assets
firebase-config.js
vercel.json            # routes / → HomePage.html
```

## 🚀 Run locally
```bash
git clone https://github.com/Faaiz-Ali-Ahmad/Zatam-to-Zim
cd Zatam-to-Zim
npm install
npm run dev        # → http://localhost:4173
```

## ☁️ Deploy
Deployed on **Vercel** as a static site. `vercel.json` maps the root URL to `HomePage.html`.

---
Made by **[Faaiz Ali Ahmad](https://github.com/Faaiz-Ali-Ahmad)** · Built on top of the [zat.am](https://zat.am) Sanskrit project.
