# Sujeeth P — Developer Portfolio

Responsive React portfolio website with a dark premium design, project showcase, skills, education and contact section. No backend or database is required.

## Run in VS Code
1. Extract the ZIP and open this folder in VS Code.
2. Install Node.js 18+ (Node.js 20 LTS recommended).
3. Open the terminal in this folder and run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite, usually http://localhost:5173.

## Build
```bash
npm run build
npm run preview
```
Production files are generated in `dist/`.

## Personalize before publishing
Edit `src/data.js`:
- Replace the email address.
- Replace GitHub and LinkedIn placeholder URLs.
- Add actual GitHub/demo URLs for each project.
- Review project descriptions and technologies so they accurately match your work.

Place your resume PDF at `public/resume.pdf` if you later add a resume download link.

## Deploy
Vercel, Netlify or Render static site:
- Build command: `npm run build`
- Output directory: `dist`

Stack: React, Vite, Framer Motion, Lucide React, custom responsive CSS. No MongoDB or backend required.
