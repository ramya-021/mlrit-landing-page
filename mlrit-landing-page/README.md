# MLR Institute of Technology — Landing Page

A landing page for MLRIT built with plain HTML, CSS, and JavaScript.

## 📁 Folder Structure

```
mlrit-landing-page/
├── index.html          # Main HTML file (open this in browser)
├── css/
│   └── style.css       # All page styling
├── js/
│   └── script.js       # Scroll animations + icon setup
├── images/
│   ├── campus.png      # ⚠️ ADD THIS: campus building photo
│   └── chairman.png    # ⚠️ ADD THIS: chairman's photo
└── README.md
```

## 🚀 How to Run in VS Code

1. **Unzip** the project folder (if downloaded as .zip) and open it in VS Code:
   `File → Open Folder → mlrit-landing-page`

2. **Add your two images** into the `images/` folder:
   - `campus.png` — photo of the campus building (used in the hero section)
   - `chairman.png` — photo of the chairman (used in the leadership section)

   Without these, the page will still work but show broken image icons in those two spots.

3. **View it live:**
   - Easiest way: install the **"Live Server"** extension in VS Code (Extensions icon → search "Live Server" → Install).
   - Right-click `index.html` → **"Open with Live Server"**.
   - It'll open in your browser and auto-refresh whenever you edit and save.

   *(Alternatively, just double-click `index.html` to open it directly in any browser — no extension needed, though auto-refresh won't work.)*

## ✏️ What You Can Customize

| Want to change...      | Edit this file |
|-------------------------|----------------|
| Text, sections, links   | `index.html`   |
| Colors, spacing, fonts  | `css/style.css` |
| Scroll animations       | `js/script.js` |
| Photos                  | Files in `images/` |

## 🎨 Notes
- Colors are defined once at the top of `style.css` under `:root` — change `--plum`, `--apricot`, etc. to re-theme the whole site instantly.
- Fonts (Fraunces + Instrument Sans) load from Google Fonts via `<link>` tags in `index.html` — you'll need internet access for them to load.
- Icons come from [Lucide](https://lucide.dev) via a CDN script.
