# Nishant Brathi — Portfolio

A React + Vite portfolio project organized from the supplied portfolio component.

## Requirements

- Node.js 18.0 or newer
- npm

## Run locally

1. Extract the ZIP.
2. Open the extracted `nishant-brathi-portfolio` folder in VS Code.
3. Open a terminal in that folder.
4. Install dependencies:

   ```bash
   npm install
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

The production-ready website files are generated in `dist/`.

## Project structure

```text
nishant-brathi-portfolio/
├── public/                 # Static public assets
├── src/
│   ├── App.jsx              # Main portfolio UI and content
│   ├── index.css            # Tailwind directives and global styles
│   └── main.jsx             # React entry point
├── .gitignore
├── index.html               # HTML document
├── package.json             # Dependencies and scripts
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── README.md
```

## Notes

- The portfolio content and links are preserved from the supplied source file.
- Three.js is included as a dependency for the interactive 3D hero.
- The design imports Manrope and DM Mono from Google Fonts at runtime.
- Add your images and other static files to `public/` and reference them with absolute paths such as `/images/project-cover.webp`.
