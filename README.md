# Min Hein Khant — Portfolio

Personal portfolio website built with **React 19**, **Vite 6**, **Tailwind CSS 4**, **Motion** and **Lucide** icons.
It includes an **interview presentation mode** designed for Microsoft Teams screen sharing.

Everything the site needs is inside this folder: source code, fonts, photos, certificates and the résumé PDF.
It does not call any external service.

---

## 1. Run it on your computer

You need **Node.js 18.18 or newer** (Node 20 or 22 recommended). Download it from https://nodejs.org.

```bash
# in this folder
npm install        # installs dependencies (once)
npm run dev        # starts a local server, usually http://localhost:5173
```

To check the production build locally:

```bash
npm run build      # creates the dist/ folder
npm run preview    # serves dist/ at http://localhost:4173
```

---

## 2. Deploy to Vercel

### Option A — GitHub + Vercel dashboard (recommended)

1. Create a free account at https://github.com and https://vercel.com (you can sign in to Vercel with GitHub).
2. On GitHub, create a new **empty** repository, for example `portfolio`.
3. Upload this project to it. Either:
   - **In the browser:** on the new repository page, click **uploading an existing file**, drag in everything in this folder **except** `node_modules` and `dist`, then click **Commit changes**; or
   - **With Git:**
     ```bash
     git init
     git add .
     git commit -m "Portfolio"
     git branch -M main
     git remote add origin https://github.com/<your-username>/portfolio.git
     git push -u origin main
     ```
4. In Vercel, click **Add New… → Project**, then **Import** your `portfolio` repository.
5. Vercel detects **Vite** automatically. Check these settings, then click **Deploy**:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. After about a minute you get a live link such as `https://portfolio-yourname.vercel.app`.

Every later `git push` (or file upload on GitHub) redeploys the site automatically.

### Option B — Vercel CLI (no GitHub)

```bash
npm install -g vercel
vercel login
vercel          # first deploy: answer the prompts (accept the detected Vite settings)
vercel --prod   # publish to your production URL
```

### Optional: a nicer address

- **Rename the free address:** Vercel → your project → **Settings → Domains** → edit the `.vercel.app` name.
- **Custom domain:** in the same place, add a domain you own and follow the DNS steps Vercel shows.

---

## 3. Presentation mode

- Click **Present** in the top bar, or open your site link with `#present` at the end
  (for example `https://portfolio-yourname.vercel.app/#present`) to start directly in presentation mode.
- Keys: **← / →** move between slides, **1–7** jump to a slide, **F** toggles full screen, **Esc** exits.
- The row of links along the bottom jumps to any slide.

Tip: before sharing your screen in Teams, press **F11** (Windows) or **Ctrl + Cmd + F** (Mac) for a full-screen browser.

---

## 4. Edit content

All text, links and image paths live in one file: **`src/content.js`**.

| To change… | Edit |
| --- | --- |
| Name, title, intro, email, LinkedIn, GitHub | `profile` |
| About facts and adaptability blocks | `stats`, `adaptability` |
| Journey milestones | `journey` |
| Projects and case studies | `projects` |
| Skills and where they were used | `skills` |
| Achievements and evidence photos | `achievements`, `photos` |
| Work experience and volunteering | `experience` |
| Presentation slides order | `slides` |

**Images** are in `public/img/`. To replace one, keep the same file name, or add a new file and update its path in `src/content.js`.
Each photo in `photos` has a `caption` (shown under the image) and an optional `pos` (crop position, for example `'50% 20%'`).

**Résumé:** replace `public/Min_Hein_Khant_Resume.pdf`, and the page previews `public/img/resume-p1.webp` and `resume-p2.webp`.

**Hero portrait:** `public/img/min-portrait-cutout.webp` is a transparent cut-out (901 × 1168).
A replacement should also be a transparent PNG/WebP cut-out with a similar portrait shape.

---

## 5. Project structure

```
├── index.html                 Page shell, title, favicon
├── package.json               Dependencies and scripts
├── vite.config.js             Vite + React + Tailwind plugins
├── vercel.json                Vercel build settings and caching
├── public/
│   ├── favicon.svg
│   ├── Min_Hein_Khant_Resume.pdf
│   └── img/                   Photos, screenshots, certificates, résumé pages
└── src/
    ├── main.jsx               App entry
    ├── App.jsx                Page layout and presentation-mode routing (#present)
    ├── content.js             ← all site content
    ├── index.css              Theme colours, fonts, base styles
    ├── fonts/                 Montserrat and Inter (self-hosted)
    └── components/
        ├── Nav.jsx            Top navigation and section tracking
        ├── Hero.jsx           First screen with the cut-out portrait
        ├── About.jsx, Journey.jsx, Projects.jsx, Skills.jsx,
        ├── Achievements.jsx, Experience.jsx, Contact.jsx
        ├── CaseStudy.jsx      Project case-study viewer
        ├── Presentation.jsx   Interview presentation mode
        ├── Overlays.jsx       Image lightbox and résumé viewer
        ├── Dialog.jsx         Accessible modal shell
        ├── icons.jsx          Lucide icons used by the site
        └── ui.jsx             Shared section, tag and link-row components
```

---

## 6. Troubleshooting

- **`npm` is not recognised:** install Node.js from https://nodejs.org, then reopen the terminal.
- **Vercel build fails with a Node error:** Vercel → project → **Settings → General → Node.js Version** → choose 20.x or 22.x, then redeploy.
- **An image does not show:** check the file name in `public/img/` matches the path in `src/content.js` exactly (paths are case-sensitive on Vercel).
- **Changes not showing after deploy:** hard-refresh the browser (Ctrl + Shift + R / Cmd + Shift + R).
