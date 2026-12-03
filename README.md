# 🧭 CareerOS – Your AI Career Companion

A single-page career guidance app for students (Class 10, Intermediate/Diploma, College). Discover careers that match your interests, follow a step-by-step roadmap, track skills, projects and hackathons, and get a weekly action plan.

Built with plain HTML, CSS and JavaScript. There is no build step and no dependencies. The animated blue background is a WebGL2 shader (ported from `blue-meshy-background.tsx`).

## Features

- Landing page with sign-in (or guest mode)
- Interest quiz that ranks 8 careers (Software, AI/ML, Data, UI/UX, Healthcare, Business, Cybersecurity and more)
- Stage-based roadmaps, skill sliders and project ideas
- Opportunity and deadline tracker (hackathons, contests, open source)
- Weekly action plan with suggestions
- Progress saved in the browser (`localStorage`)
- Animated WebGL2 blue mesh background across the whole app

## Project structure

```
.
├── index.html     # the whole app (HTML + CSS + JS)
├── vercel.json    # Vercel config (clean URLs, basic headers)
├── .gitignore
└── README.md
```

## Run locally

Open `index.html` in a modern browser. Or serve it:

```bash
npx serve .
# or
python3 -m http.server 3000
```

## Deploy to GitHub and Vercel

1. Create a new empty repo on GitHub (for example `careeros`).
2. Upload these files to the repo root (drag and drop on GitHub, or use git):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: CareerOS"
   git branch -M main
   git remote add origin https://github.com/<your-username>/careeros.git
   git push -u origin main
   ```
3. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
4. Leave the settings as they are: Framework Preset **Other**, no build command, no output directory. Click **Deploy**.

Every push to `main` redeploys automatically.

## Customising

- **Careers, skills, roadmaps:** edit the `CAR` array in the `<script>` of `index.html`.
- **Opportunities:** edit the `OPP` array.
- **Background look:** tweak the constants at the top of the background script (`ZOOM`, `TIME_F`, `SWIRL`, `OCT`, `SCALE`). Lower `OCT` or `SCALE` if it runs slowly on weak devices.
- **Colours:** CSS variables are at the top of the `<style>` block.

## Browser support

Needs WebGL2 (all current Chrome, Edge, Firefox and Safari 15+). Without it, the app shows a static blue gradient instead. The animation is paused for users who prefer reduced motion.

## Notes

- Fonts (Inter, Inter Tight) load from Google Fonts. The app falls back to system fonts if they are blocked.
- Data stays in the user's browser; nothing is sent to a server.
