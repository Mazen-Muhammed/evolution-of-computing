# Section Plan: Intro / Landing Page

> Make sure you have read **[PROJECT_GUIDE.md](../PROJECT_GUIDE.md)** first for team rules and Git/GitHub steps.

## Quick Info
- **Team:** Mazen & 3okasha
- **Files You Own:** `index.html`, `css/intro.css`
- **Git Branch:** `intro`
- **CSS Scope Class:** `.intro` (put this before every selector in `css/intro.css`)
- **HTML `id` Prefix:** `intro-` (examples: `intro-section`, `intro-start-btn`)
- **Assets Prefix:** `assets/intro-...` (if you add any icons or graphics)
- **Links To:** `era-1940.html` ("Start the Journey") and `team.html` ("Meet the Team")

---

## Visual Direction & Atmosphere

A sleek, timeless **interactive museum opening screen** — deep dark navy background with a subtle Pure-CSS dot/circuit grid and soft ambient light, building excitement before jumping back in time to 1940.

### Recommended Color Palette
- **Background:** Deep dark navy (`#060b14`) with a subtle repeating dot grid (`radial-gradient`) and a soft radial center glow (`rgba(56, 189, 248, 0.12)`)
- **Primary Text:** Crisp white (`#f8fafc`)
- **Subtitle Text:** Cool slate (`#94a3b8`)
- **Primary CTA Button:** Bright cyan-to-blue glow (`#38bdf8` → `#2563eb`)
- **Mini Era Card Accents:**
  - `1940s`: Brass Gold (`#d9a441`)
  - `1970s`: CRT Neon Green (`#00ff41`)
  - `1990s`: Win95 Teal (`#14b8a6`)
  - `Modern`: Electric Cyan (`#38bdf8`)

---

## Page Layout

Centered, clean hero layout that fits comfortably in one screen on desktop and stacks smoothly on mobile:

```text
+----------------------------------------------------------------------+
|                [ INTERACTIVE TIMELINE • 1940 – PRESENT ]             |
|                                                                      |
|                     THE EVOLUTION OF COMPUTING                       |
|                                                                      |
|      From room-sized vacuum tubes and glowing green terminals        |
|       to pocket intelligence — solve each era's challenge to         |
|                     unlock the next chapter.                         |
|                                                                      |
|            [ Start the Journey → ]    [ Meet the Team ]              |
|                                                                      |
|  +--------------+ +--------------+ +--------------+ +--------------+ |
|  | 01 • 1940s   | | 02 • 1970s   | | 03 • 1990s   | | 04 • Modern  | |
|  | ENIAC Binary | | Terminal CLI | | PC & Win95   | | Cloud & AI   | |
|  +--------------+ +--------------+ +--------------+ +--------------+ |
+----------------------------------------------------------------------+
```

---

## Detailed Breakdown of What to Build

### 1. Hero Header Block
- **Top Pill Badge:** `INTERACTIVE TIMELINE • 1940 – PRESENT`
- **Main Title:** `The Evolution of Computing` (large, bold display heading with a subtle light-to-cyan gradient)
- **Short Subtitle (2 lines):** Briefly explains that visitors will travel through computing history and solve a pure HTML & CSS challenge in each era to unlock the next chapter.
- **Action Buttons:**
  - **Primary Button:** **`Start the Journey →`** linking to `era-1940.html` (glowing border/shadow, slight upward lift and sliding arrow on hover)
  - **Secondary Subtle Link:** **`Meet the Team`** linking to `team.html`

### 2. 4-Era Visual Roadmap Strip
A responsive 4-column row (2×2 on tablet, 1 column on phone) giving visitors a quick visual preview of the 4 chapters ahead:
1. **`01 • 1940s` — ENIAC & Binary:** Vintage switches & vacuum-tube computing *(Brass Gold top border)*
2. **`02 • 1970s` — The Terminal Era:** Retro CRT screens & UNIX commands *(Neon Green top border)*
3. **`03 • 1990s` — Personal Computers:** Classic Windows 95 desktop & GUI *(Win95 Teal top border)*
4. **`04 • Modern` — Modern Computing:** Smartphones, cloud, AI & quantum *(Electric Cyan top border)*

*(Keep these as clean visual preview cards so visitors naturally click **`Start the Journey →`** to start at Chapter 01 — the top fixed timeline bar already lets anyone jump directly to any era anytime!)*

### 3. Pure-CSS Motion & Polish
- Subtle background dot grid using CSS `radial-gradient` (zero external images needed).
- Smooth entrance animation (`@keyframes intro-fade-up`) on the title and roadmap strip when the page loads.

---

## Handy CSS Reference Snippets

### 1. Subtle Dot-Grid Background
```css
.intro {
  background-color: #060b14;
  background-image:
    radial-gradient(circle at 50% 25%, rgba(56, 189, 248, 0.14), transparent 55%),
    radial-gradient(rgba(255, 255, 255, 0.08) 1px, transparent 1px);
  background-size: 100% 100%, 28px 28px;
}
```

### 2. Smooth Fade-Up Entrance Animation
```css
@keyframes intro-fade-up {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.intro .intro-hero {
  animation: intro-fade-up 0.7s ease forwards;
}
```

---

## Final Checklist Before Opening Your Pull Request

- [ ] Pure HTML5 and Vanilla CSS3 only (zero JavaScript, zero frameworks)
- [ ] All styles are inside `css/intro.css` and scoped under `.intro`
- [ ] All HTML `id`s and CSS `@keyframes` start with `intro-`
- [ ] Bold hero title, short subtitle, and clear **`Start the Journey →`** button linking to `era-1940.html`
- [ ] Secondary **`Meet the Team`** link points to `team.html`
- [ ] 4-era roadmap strip looks balanced on desktop (4 columns), tablet (2×2), and mobile (1 column)
- [ ] Only `index.html` and `css/intro.css` (and any `assets/intro-*` files) were modified
- [ ] Pushed to branch `intro` and opened a Pull Request into `main`
