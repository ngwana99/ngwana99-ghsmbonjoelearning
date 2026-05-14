# GHS Mbonjo CS Platform — GitHub Pages Edition

A static, server-free version of the GHS Mbonjo Computer Science learning platform for Form 5 students.

## What changed from the original?

The original required a Node.js/Express backend server. This version runs **entirely in the browser** using `localStorage` — no server needed.

| Feature | Original | GitHub Pages |
|---|---|---|
| Login tracking | Server database | `localStorage` |
| Quiz results | Server database | `localStorage` |
| Structured grades | Server database | `localStorage` |
| Session duration | Server API | `localStorage` |
| Admin dashboard | Live from server | From browser storage |
| CSV Export | Server endpoint | Client-side download |
| Data persistence | Across all devices | Per browser/device |

> ⚠️ **Important:** Because GitHub Pages is static hosting, all data is stored in the student's browser. Each device has its own data — data is not shared across devices or students. The admin view shows data from whoever is using that browser.

## How to deploy

### Option A — GitHub Pages (recommended)

1. Create a new GitHub repository (e.g. `ghs-mbonjo-cs`)
2. Upload all the files from this folder to the repo root
3. Go to **Settings → Pages → Source** → select **GitHub Actions**
4. Push to `main` — the site deploys automatically
5. Your URL will be: `https://YOUR_USERNAME.github.io/REPO_NAME/`

### Option B — Manual Pages (no Actions)

1. Create repo, upload files
2. Go to **Settings → Pages → Source** → select **Deploy from branch → main → / (root)**
3. Wait ~60 seconds for deployment

## Files

| File | Description |
|---|---|
| `index.html` | Login page |
| `part2_platform.html` | Main platform & admin dashboard |
| `part3_quiz.html` | Interactive quizzes |
| `part4_structured.html` | Structured questions & grading |
| `part5_mockpapers.html` | Mock exam papers |
| `part6_setup.html` | Setup guide |
| `part7_hihs2024.html` | HIHS 2024 papers |

## Admin access

Login with CIN: **ADMIN2026**

The admin dashboard reads all data from the browser's `localStorage`.

## Teacher: Mr Ngwana Joshua
GHS Mbonjo Limbe – Department of Computer Science – Form 5 CS 0595
