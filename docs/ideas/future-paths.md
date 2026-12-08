# Bonus Idea: Interactive "Choose Your Future" Multi-Path Ending

- **Proposed by:** Mazen
- **Status:** Future Idea (build if we finish all main pages early!)
- **Target Page:** `future.html` (or a new section below the Modern Computing Era cards)

---

## The Idea

After visitors finish reading about the Modern Computing Era, give them an interactive **"Choose Your Future"** experience where they pick which future path of computing they think will shape 2026 and beyond — using **100% Pure HTML & CSS**!

Instead of just reading static cards, clicking a path dynamically reveals a tailored **"Future Timeline Card"** and subtly shifts the page's ambient glow color to match that choice.

---

## The 3 Future Paths

Visitors pick one of 3 clickable choice cards (powered by hidden `<input type="radio" name="future-path">` + `<label>`):

1. **AGI & Autonomous AI (`#future-agi`) — Cyan Glow (`#38bdf8`)**
   - *Vision:* General-purpose AI systems collaborating with humans to accelerate medicine, physics, and software engineering.
2. **Brain-Computer Interfaces (`#future-bci`) — Purple/Magenta Glow (`#a855f7`)**
   - *Vision:* Direct neural links replacing keyboards, mice, and screens — turning thought itself into the user interface.
3. **Biological & Quantum Computing (`#future-bio`) — Emerald Glow (`#34d399`)**
   - *Vision:* Moving beyond traditional silicon chips with DNA molecular storage and room-temperature quantum processors.

*(Optional expansion: We could also bring back the **Crossroads** idea — letting visitors choose between **Classical Silicon/AI** vs. **Quantum Computing** as a branching chapter before the ending!)*

---

## How It Works in Pure CSS (No JavaScript!)

1. Place 3 hidden radio inputs inside `<section class="future">` using `.sr-only` (`#future-agi`, `#future-bci`, `#future-bio`).
2. Style their `<label>` elements as 3 glowing choice cards.
3. Place 3 timeline detail panels underneath (hidden by default with `display: none`).
4. Use `:has()` to reveal the matching panel and shift the glow accent color:
   ```css
   .future:has(#future-agi:checked) .future-panel--agi { display: block; }
   .future:has(#future-bci:checked) .future-panel--bci { display: block; }
   .future:has(#future-bio:checked) .future-panel--bio { display: block; }
   ```
5. *(Optional unlock touch)* Keep the **"Meet the Team →"** button dimmed until at least one radio option is selected:
   ```css
   .future:has(input[name="future-path"]:checked) .future-team-btn {
     opacity: 1;
     pointer-events: auto;
   }
   ```
