# The Evolution of Computing

Welcome to our **Web Pages Programming** team project!

We're building a fun, interactive story website about the history (and future) of computers. Every era is its own page with its own retro/modern look and a small **pure CSS puzzle** you have to solve to unlock the next era.

## The Main Rule

**Pure HTML5 and Vanilla CSS3 only.**
- No JavaScript
- No Bootstrap, Tailwind, or other frameworks
- No npm or build tools

All puzzles and unlocks work with clever CSS (`:has()`, `:checked`, `:valid`, and `pointer-events: none`).

## Project Files

Each person works on their own HTML and CSS file so we don't step on each other's toes:

```text
evolution-of-computing/
├── index.html          +  css/intro.css         -> Intro / Start page
├── era-1940.html       +  css/era-1940.css      -> 1940s ENIAC (5-bit binary switches)
├── era-1970.html       +  css/era-1970.css      -> 1970s Terminal (type "boot" puzzle)
├── era-1990.html       +  css/era-1990.css      -> 1990s Windows 95 (close 3 error popups)
├── crossroads.html     +  css/crossroads.css    -> Classical vs. Quantum choice
├── future.html         +  css/future.css        -> 2026 & Beyond ending
├── css/global.css                               -> Shared reset & top timeline bar (don't edit without asking the team)
└── assets/                                      -> Put any images or SVGs here
```

## Two Quick Rules Before You Code

Just in case we combine all pages into one big scrolling page later, follow these two simple habits:

1. **Keep your CSS inside your page class.**
   Put your page class before your selectors in your CSS file (for example, `.era-1940 h1 { ... }` instead of just `h1 { ... }`).
2. **Start your HTML `id`s with your page name.**
   For example: `e1940-b16`, `e1970-cmd`, `e1990-popup1`. That way no two pages ever use the same `id`.

## How to Work with Git (Step by Step)

Never push straight to `main`. Make your own branch, edit **only your files**, and open a Pull Request when you're ready.

**1. Download the project (first time only):**
```bash
git clone https://github.com/Mazen-Muhammed/evolution-of-computing.git
cd evolution-of-computing
```

**2. Create your own branch:**
```bash
git checkout main
git pull origin main
git checkout -b era-1940
```
*(Change `era-1940` to your own page name.)*

**3. Save and upload your changes:**
```bash
git add era-1940.html css/era-1940.css
git commit -m "Build the 1940s ENIAC page"
git push -u origin era-1940
```

**4. Open a Pull Request:**
Go to the repo on GitHub, click **Compare & pull request**, and we'll review and merge it into `main`.

## Previewing Your Work

Just double-click your `.html` file to open it in your browser (or use the **Live Server** extension in VS Code).
