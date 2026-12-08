# The Evolution of Computing

An interactive, gamified multi-page storytelling website built for the university **Web Pages Programming** team project. Each historical era has its own distinct visual theme and a **Pure CSS** mini-puzzle that unlocks the path to the next era.

## Tech Stack & Strict Rules

- **Allowed:** Pure **HTML5** and **Vanilla CSS3** only.
- **Strictly Forbidden:** No JavaScript, no CSS frameworks (Bootstrap, Tailwind, etc.), and no build tools (`npm`, Vite, etc.).
- **CSS Interactivity:** Built using `:has()`, `:checked`, `:not(:checked)`, `:valid` (with HTML `pattern`), and locking states (`pointer-events: none` / `display: none`).

## Project Structure

```text
evolution-of-computing/
├── index.html               # Intro / Hero page
├── era-1940.html            # 1940s ENIAC (5-bit binary puzzle)
├── era-1970.html            # 1970s Terminal Era (command puzzle)
├── era-1990.html            # 1990s Win95 GUI (error popup puzzle)
├── crossroads.html          # Classical vs. Quantum branching paths
├── future.html              # 2026 & Beyond interactive ending
├── README.md                # Project overview & team Git guide
├── css/
│   ├── global.css           # Shared reset, variables, fixed timeline nav
│   ├── intro.css
│   ├── era-1940.css
│   ├── era-1970.css
│   ├── era-1990.css
│   ├── crossroads.css
│   └── future.css
└── assets/                  # Lightweight images & SVGs
```

## Scoping Rules (Conflict-Free & Merge-Ready)

To avoid CSS/ID conflicts (and allow an optional single-page merge later):

1. Wrap each page's main content in a unique section class (e.g., `<section class="era-1940">`).
2. Scope all page-specific CSS selectors under that class (e.g., `.era-1940 .switch`).
3. Prefix all HTML `id` attributes with your page prefix (e.g., `e1940-b16`, `e1970-cmd`, `e1990-win1`).

## Team Git Workflow

`main` stays clean at all times. Each teammate works on their own branch and only edits their assigned HTML and CSS files.

```bash
# 1. Clone the repository
git clone https://github.com/Mazen-Muhammed/evolution-of-computing.git
cd evolution-of-computing

# 2. Make sure main is up to date, then create your branch
git checkout main
git pull origin main
git checkout -b era-1940   # replace with your assigned page/branch name

# 3. Work ONLY on your assigned .html and .css files, then commit
git add era-1940.html css/era-1940.css
git commit -m "Build 1940s ENIAC page and binary puzzle"

# 4. Push your branch and open a Pull Request to main on GitHub
git push -u origin era-1940
```

## Deployment

Static deployment via **Vercel** linked to the `main` branch on GitHub.
