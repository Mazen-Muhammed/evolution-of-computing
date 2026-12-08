# Project Guide — The Evolution of Computing

Hey team! Read this guide before writing any code. It explains **what we are building**, **who is working on what**, and **how we use Git and GitHub together** step by step (even if you have never used Git before).

---

## 1. What Are We Building?

We are building **The Evolution of Computing** — an interactive story website for our **Web Pages Programming** course.

Instead of making a boring static essay about computer history, we are turning history into a **playable journey**:
- Each historical era gets its own page with a visual style inspired by that time period (1940s vintage paper & switches, 1970s green CRT terminal, 1990s Windows 95 desktop, and today's modern/futuristic look).
- On each era page, the visitor explores a short story about that era and completes a small **interactive mini-challenge** to unlock the button to move forward to the next era.
- At the end of the journey, visitors can also explore our **Meet the Team** page, where every member of our team has their own dedicated section with their photo, name, and role.

### The Visitor Journey

```text
Intro (Landing) ──► 1940s: ENIAC ──► 1970s: Terminal ──► 1990s: PC & GUI ──► Modern Era & Future ──► Meet the Team
```

### Course Boundary (Keep It Pure & Simple)
- This project uses **only plain HTML and CSS** — no JavaScript, no CSS frameworks (no Bootstrap or Tailwind), and no extra build tools.
- Every interactive challenge is built with pure HTML & CSS so the code stays clean, lightweight, and easy for every single teammate to explain during our university presentation.

---

## 2. Who Is Working on What?

We split the website into separate pages so pairs can work at the same time without overwriting each other's code. Every section has its own detailed guide inside the `docs/` folder — **always read your section's guide before starting**.

| Team Members | Section | Files You Own | Git Branch | Section Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Mazen & 3okasha** | Intro / Landing Page | `index.html`, `css/intro.css` | `intro` | [docs/intro.md](docs/intro.md) |
| **Mazen & 3okasha** | 1940s: ENIAC | `era-1940.html`, `css/era-1940.css` | `era-1940` | [docs/era-1940.md](docs/era-1940.md) |
| **Mazen & 3okasha** | Meet the Team | `team.html`, `css/team.css` | `team` | [docs/team.md](docs/team.md) |
| **Malek & Mohamed Ibrahim** | 1970s: Terminal Era | `era-1970.html`, `css/era-1970.css` | `era-1970` | [docs/era-1970.md](docs/era-1970.md) |
| **Salem & Ayman** | 1990s: PC & GUI | `era-1990.html`, `css/era-1990.css` | `era-1990` | [docs/era-1990.md](docs/era-1990.md) |
| **Elnagar & Abdeltawab** | Modern Era & Future | `future.html`, `css/future.css` | `modern-future` | [docs/modern-future.md](docs/modern-future.md) |

### Quick Idea Summary for Each Pair
- **Mazen & 3okasha (Intro, 1940s, Team):** Welcome visitors on the Intro page, build the 1940s vintage ENIAC experience with a binary switch challenge, and build the Meet the Team landing page featuring one section per teammate (photo, name, and role).
- **Malek & Mohamed Ibrahim (1970s):** Bring back the retro black-and-neon-green terminal era with a command-typing challenge that "boots" the system to unlock the 1990s.
- **Salem & Ayman (1990s):** Recreate the nostalgic Windows 95 desktop vibe with classic popups that visitors close to clear the screen and unlock the Modern Era.
- **Elnagar & Abdeltawab (Modern Era & Future):** Showcase how computing evolved into today's modern era — smartphones, the cloud, AI, and quantum frontiers — with a sleek dark glassmorphism design.

---

## 3. Team Rules (So We Never Break Each Other's Work)

Please follow these 5 simple rules whenever you work on the project:

1. **Only edit your own files.**
   Do not modify another pair's HTML or CSS files. Do not edit `css/global.css` or the top navigation bar without checking with Mazen first.
2. **Keep your CSS inside your page's class.**
   Every page wraps its content in a section class (`.intro`, `.era-1940`, `.era-1970`, `.era-1990`, `.future`, or `.team`). Always put that class in front of your CSS selectors (for example: `.era-1970 h1 { ... }` instead of just `h1 { ... }`). That way, your styles can never accidentally change another page's look.
3. **Start every HTML `id` with your page prefix.**
   - Intro: `intro-...`
   - 1940s: `e1940-...`
   - 1970s: `e1970-...`
   - 1990s: `e1990-...`
   - Modern & Future: `future-...`
   - Team: `team-...`
4. **Name your images clearly inside `assets/`.**
   Put any photos, icons, or SVGs inside the `assets/` folder with your prefix (for example: `assets/e1970-screen.svg` or `assets/team-malek.jpg`). Keep images lightweight and avoid broken external links.
5. **Never push directly to `main`.**
   Always work on your assigned branch from the table above, push to that branch, and open a **Pull Request (PR)** on GitHub so we can review it before merging into `main`.

---

## 4. How We Use Git & GitHub (Beginner-Friendly Guide)

If you have never used Git or GitHub before, don't worry — here is what the words mean in plain English:

- **Repository (repo):** The shared project folder stored on GitHub.
- **`main` branch:** The clean, official version of our website. Nobody edits `main` directly.
- **Your branch (e.g., `era-1970`):** Your pair's private workspace copy where you build and test safely.
- **Commit:** A saved checkpoint of your changes (like hitting Save with a short label describing what you did).
- **Push:** Uploading your saved commits from your laptop to GitHub.
- **Pull:** Downloading the latest commits from GitHub onto your laptop.
- **Pull Request (PR):** Asking to merge your finished branch into `main` so everyone can review it first.

---

### Step 0: One-Time Setup (Do This Once)
1. Accept your collaborator invitation on GitHub:
   https://github.com/Mazen-Muhammed/evolution-of-computing/invitations
2. Make sure [Git](https://git-scm.com/downloads) is installed on your computer.
3. Open a terminal (Command Prompt, PowerShell, or VS Code Terminal) and tell Git your name and GitHub email:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your-github-email@example.com"
   ```

---

### Step 1: Download the Project to Your Computer (First Time Only)
```bash
git clone https://github.com/Mazen-Muhammed/evolution-of-computing.git
cd evolution-of-computing
```

---

### Step 2: Move to Your Assigned Branch

Since you are working in pairs on the same branch:

- **If you are the FIRST person in your pair to start**, create the branch from the latest `main`:
  ```bash
  git checkout main
  git pull origin main
  git checkout -b era-1970
  ```
  *(Replace `era-1970` with your assigned branch name from the table above!)*

- **If your partner already created and pushed the branch**, switch to that same branch instead of making a new one:
  ```bash
  git fetch origin
  git checkout era-1970
  git pull origin era-1970
  ```

---

### Step 3: Every Time You Sit Down to Work
Before editing anything, always pull the latest updates so you and your partner stay in sync:
```bash
git pull origin era-1970
```
*(Use your own branch name.)*

Then edit **only your assigned `.html`, `.css`, and `assets/` files**. To preview your page, double-click your `.html` file in File Explorer or use the **Live Server** extension in VS Code.

---

### Step 4: Save and Push Your Work to GitHub

1. **Check which files you changed:**
   ```bash
   git status
   ```
   Make sure **only your files** appear in the list! (If you see a file that belongs to someone else, undo your change to it with `git checkout -- filename`.)

2. **Stage ONLY your files** (listing them by name is much safer than `git add .`):
   ```bash
   git add era-1970.html css/era-1970.css
   ```
   *(If you added images, include them too: `git add assets/e1970-example.svg`.)*

3. **Create a commit with a clear, short message:**
   ```bash
   git commit -m "Build 1970s terminal layout and boot puzzle"
   ```

4. **Push your branch to GitHub:**
   ```bash
   git push -u origin era-1970
   ```
   *(Replace `era-1970` with your branch name.)*

---

### Step 5: Open a Pull Request (When Your Section Is Ready)
1. Go to our GitHub page: https://github.com/Mazen-Muhammed/evolution-of-computing
2. You will see a yellow banner at the top with a green **"Compare & pull request"** button — click it.
   *(Or click the **Pull requests** tab → **New pull request**.)*
3. Double-check the two dropdowns at the top:
   - **base:** `main`
   - **compare:** your branch (for example, `era-1970`)
4. Write a clear title (like `Add 1970s Terminal Era page`) and a quick note explaining what you built.
5. Click **Create pull request**.
6. Wait for Mazen to review and merge it into `main` — please don't merge your own PR without a quick check first!

---

## 5. Quick Fixes If You Get Stuck

- **"My `git push` was rejected!"**
  This usually means your partner pushed new work to your branch before you. Just pull their changes first, then push again:
  ```bash
  git pull origin your-branch-name
  git push origin your-branch-name
  ```
- **"I accidentally edited someone else's file!"**
  Undo your edits to that single file with:
  ```bash
  git checkout -- path/to/file
  ```
- **"How do I check which branch I'm currently on?"**
  Run `git branch` — the branch with the `*` star next to it is the one you are on. If you are on `main`, switch to your branch before committing!
- **Never run `git push --force`**, and never commit directly to `main`. When in doubt, message the group chat before running a command you aren't sure about!

---

## 6. Ideas & Future Features (Bonus Upgrades)

First, we focus on finishing all 6 core pages cleanly and on time. If we have extra time before the deadline, this is where we collect bonus ideas to make the project even cooler!

Want to suggest an idea? Add it to the list below with **your name**, a short summary, and (if it's a big feature) create a small `.md` file for it inside `docs/ideas/`.

### Proposed Ideas
1. **Interactive "Choose Your Future" Multi-Path Ending** *(Proposed by **Mazen**)*
   Add a second interactive section on the Modern & Future page where visitors choose between multiple future computing paths (like *AGI*, *Brain-Computer Interfaces*, and *Biological / Quantum Computing*) using pure CSS radio buttons to reveal tailored future timeline predictions and shifting neon themes.
   👉 Full idea plan: [docs/ideas/future-paths.md](docs/ideas/future-paths.md)
