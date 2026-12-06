# Ahmed Moutii Kalkhi — Portfolio

Personal portfolio for Ahmed Moutii Kalkhi, a Computer Science and Multimedia student at ISITCom in Sousse, Tunisia.

The site presents Ahmed's education, professional experience, software projects, technical skills, photography, design work, and contact details in a responsive Svelte interface.

## Built with

- Svelte 5
- TypeScript
- Vite
- Tauri tooling included for desktop packaging
- CSS with responsive layouts and reduced-motion support

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite. To create a production build:

```bash
npm run build
npm run preview
```

## Project structure

```text
src/App.svelte       Main page content and portfolio data
src/app.css          Visual system and responsive styles
src/main.ts          Application entry point
public/portfolio/    Source portfolio images
dist/                Generated production build
schemas/             JSON documentation for portfolio content
```

`node_modules/`, local environment files, and Svelte/Vite caches are excluded from Git. The `dist/` folder is kept in the repository so the generated site is available as a static artifact.

## Content schema

The content model is documented in [`schemas/portfolio.schema.json`](schemas/portfolio.schema.json). It describes the objects used by the portfolio for photographs, design work, work experience, software projects, and skills.

## Portfolio flow

GitHub renders this Mermaid diagram directly in the README.

```mermaid
flowchart LR
    Visitor[Visitor] --> Hero[Accueil]
    Hero --> About[À propos]
    Hero --> Experience[Parcours]
    Hero --> Projects[Projets]
    Hero --> Expertise[Expertise]
    Hero --> Creations[Créations]
    Hero --> Contact[Contact]

    Projects --> ProjectData[(Project data)]
    Experience --> ExperienceData[(Experience data)]
    Expertise --> Skills[(Skills data)]
    Creations --> Photos[(Portfolio images)]

    ExperienceData --> App[src/App.svelte]
    ProjectData --> App
    Skills --> App
    Photos --> Public[public/portfolio]
    App --> Styles[src/app.css]
    Public --> Build[dist/ production build]
    Styles --> Build
```

## Deployment

The project can be deployed to any static host that supports a Vite build. Run `npm run build` and publish the generated `dist/` directory.

## Contact

Ahmed Moutii Kalkhi  
Email: ahmedmoutiikalkhi@gmail.com
