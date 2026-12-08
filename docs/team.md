# Section Plan: Meet the Team

> Make sure you have read **[PROJECT_GUIDE.md](../PROJECT_GUIDE.md)** first for team rules and Git/GitHub steps.

## Quick Info
- **Team:** Mazen & 3okasha
- **Files You Own:** `team.html`, `css/team.css`
- **Git Branch:** `team`
- **CSS Scope Class:** `.team` (put this before every selector in `css/team.css`)
- **HTML `id` Prefix:** `team-` (examples: `team-section`, `team-mazen`, `team-3okasha`)
- **Assets Prefix:** `assets/team-...` (teammate photos like `assets/team-mazen.jpg`)
- **Links To:** Each member's era page + `index.html` ("Restart Journey")

---

## Visual Direction & Atmosphere

A sleek, modern **editorial landing page** that flows naturally out of the Modern Computing Era page (`future.html`). Every team member gets their own dedicated horizontal spotlight section, with a subtle accent color matching the historical era they built!

### Recommended Color Palette
- **Page Background:** Deep dark slate (`#0b1120`)
- **Member Section Surface:** Subtle alternating contrast (`rgba(255, 255, 255, 0.03)` with a thin divider border `rgba(255, 255, 255, 0.08)`)
- **Primary Text:** Crisp white (`#f8fafc`)
- **Body / Bio Paragraph Text:** Soft cool gray (`#cbd5e1`)
- **Era Accent Colors** (used for each member's photo border glow, era pill, and role title):
  - **Intro / 1940s / Team (Mazen & 3okasha):** Warm Brass Gold (`#d9a441`)
  - **1970s Terminal (Malek & Mohamed Ibrahim):** Retro Neon Green (`#00ff41`)
  - **1990s PC & GUI (Salem & Ayman):** Classic Win95 Teal (`#14b8a6`)
  - **Modern Computing (Elnagar & Abdeltawab):** Modern Electric Cyan (`#38bdf8`)

---

## Page Layout (Hero + 8 Alternating Spotlight Sections)

```text
+----------------------------------------------------------------------+
|                      [ OUR TEAM • 8 BUILDERS ]                       |
|                           Meet the Team                              |
|        The students behind "The Evolution of Computing."             |
|   [Mazen] [3okasha] [Malek] [Mohamed] [Salem] [Ayman] [Elnagar] ...  |
+----------------------------------------------------------------------+

+----------------------------------------------------------------------+
|  +--------------+    [ 01 // INTRO • 1940S • TEAM ]                  |
|  |              |    Mazen                                           |
|  |    PHOTO     |    Role in the Team                                |
|  |  (Rounded)   |    Short 2–3 sentence paragraph describing Mazen   |
|  |              |    and what he contributed to the project.         |
|  +--------------+    [ View Their Era → ]                            |
+----------------------------------------------------------------------+

+----------------------------------------------------------------------+
|  [ 02 // INTRO • 1940S • TEAM ]                     +--------------+ |
|  3okasha                                            |              | |
|  Role in the Team                                   |    PHOTO     | |
|  Short 2–3 sentence paragraph describing 3okasha    |  (Rounded)   | |
|  and what he contributed to the project.            |              | |
|  [ View Their Era → ]                               +--------------+ |
+----------------------------------------------------------------------+

                      ... (repeats for all 8 members) ...

+----------------------------------------------------------------------+
|                  [ ↺ Restart the Journey (index.html) ]              |
+----------------------------------------------------------------------+
```

*(On mobile/tablet screens below `768px`, every member section stacks cleanly with the **photo on top** and the text centered/readable underneath.)*

---

## Detailed Breakdown of What to Build

### 1. Hero Header & Quick-Jump Bar
- **Small Pill Tag:** `OUR TEAM • WEB PAGES PROGRAMMING`
- **Main Title:** `Meet the Team`
- **Short Intro Line:** A friendly 1–2 sentence introduction to our university team and what we built together.
- **Quick-Jump Name Pills:** 8 clickable anchor links (`<a href="#team-mazen">Mazen</a>`, etc.) so visitors — or instructors during the defense — can smoothly jump straight to any teammate's section!

### 2. The 8 Dedicated Member Sections
Give each teammate their own `<article class="team-member ...">` with a unique `id`:

| # | Member | Section `id` | Photo File (`assets/`) | Era Accent | Links To |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Mazen** | `team-mazen` | `assets/team-mazen.jpg` | Brass Gold (`--accent-1940`) | `era-1940.html` |
| 2 | **3okasha** | `team-3okasha` | `assets/team-3okasha.jpg` | Brass Gold (`--accent-1940`) | `era-1940.html` |
| 3 | **Malek** | `team-malek` | `assets/team-malek.jpg` | Neon Green (`--accent-1970`) | `era-1970.html` |
| 4 | **Mohamed Ibrahim** | `team-mohamed` | `assets/team-mohamed.jpg` | Neon Green (`--accent-1970`) | `era-1970.html` |
| 5 | **Salem** | `team-salem` | `assets/team-salem.jpg` | Win95 Teal (`--accent-1990`) | `era-1990.html` |
| 6 | **Ayman** | `team-ayman` | `assets/team-ayman.jpg` | Win95 Teal (`--accent-1990`) | `era-1990.html` |
| 7 | **Elnagar** | `team-elnagar` | `assets/team-elnagar.jpg` | Modern Cyan (`--accent-modern`) | `future.html` |
| 8 | **Abdeltawab** | `team-abdeltawab` | `assets/team-abdeltawab.jpg` | Modern Cyan (`--accent-modern`) | `future.html` |

**Every member section includes:**
1. **Photo:** Square or portrait frame (e.g., `240px × 240px` or `aspect-ratio: 1 / 1`) with `object-fit: cover`, rounded corners, and a subtle colored glow matching their era.
2. **Era Badge:** Short tag like `03 // 1970S • TERMINAL ERA`.
3. **Name:** Large, bold heading.
4. **Role in the Team:** Highlighted subtitle in their era accent color *(collect each member's preferred role title before finalizing!)*.
5. **Short Bio Paragraph (2–3 sentences):** A friendly little paragraph describing who they are, their interests, and what they built/contributed to the project.
6. **Direct Page Link:** A sleek button like `Explore Their Era →` pointing directly to the page they worked on (plus an optional GitHub profile link if desired).

### 3. Bottom Footer Call-to-Action
- A clean closing note thanking visitors for exploring *The Evolution of Computing*, paired with a **`↺ Restart Journey`** button linking back to `index.html`.

---

## Handy CSS Reference Snippets

### 1. Alternating Left/Right Spotlight Rows (Pure CSS!)
```css
.team .team-member {
  display: flex;
  align-items: center;
  gap: 3rem;
  max-width: 960px;
  width: 100%;
  padding: 2.5rem;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  scroll-margin-top: calc(var(--nav-height) + 24px); /* Keeps anchor jumps below fixed nav */
}

/* Automatically flip every 2nd teammate so photos alternate Left / Right */
.team .team-member:nth-of-type(even) {
  flex-direction: row-reverse;
}

@media (max-width: 768px) {
  .team .team-member,
  .team .team-member:nth-of-type(even) {
    flex-direction: column;
    text-align: center;
    gap: 1.5rem;
  }
}
```

### 2. Per-Era Accent Color Using a CSS Variable
```css
.team .team-member--1940   { --member-accent: #d9a441; }
.team .team-member--1970   { --member-accent: #00ff41; }
.team .team-member--1990   { --member-accent: #14b8a6; }
.team .team-member--modern { --member-accent: #38bdf8; }

.team .team-member__photo {
  width: 220px;
  height: 220px;
  object-fit: cover;
  border-radius: 16px;
  border: 2px solid var(--member-accent);
  box-shadow: 0 0 24px color-mix(in srgb, var(--member-accent) 25%, transparent);
}
```

---

## Final Checklist Before Opening Your Pull Request

- [ ] Pure HTML5 and Vanilla CSS3 only (zero JavaScript, zero frameworks)
- [ ] All styles are inside `css/team.css` and scoped under `.team`
- [ ] All HTML `id`s start with `team-`
- [ ] All 8 teammates have their own dedicated section with **photo**, **name**, **role**, **short descriptive paragraph**, and **link to their era**
- [ ] Teammate photos are compressed/lightweight and placed inside `assets/team-<name>.jpg`
- [ ] Clicking any quick-jump name pill smoothly scrolls to that teammate (not hidden behind the fixed top nav bar thanks to `scroll-margin-top`)
- [ ] Alternating layout looks crisp on desktop and stacks cleanly on mobile
- [ ] Bottom **`↺ Restart Journey`** button links back to `index.html`
- [ ] Only `team.html`, `css/team.css`, and `assets/team-*` files were modified
- [ ] Pushed to branch `team` and opened a Pull Request into `main`
