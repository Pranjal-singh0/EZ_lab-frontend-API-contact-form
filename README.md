# EZ Labs – Frontend Assignment (Single Page)

## What this project contains
- React + Vite + TailwindCSS single-page app
- Sections: Hero, About Team, About Us, Services, Portfolio, Contact Form
- Contact form integrated with the provided API:
  `POST https://vernanbackend.ezlab.in/api/contact-us/`
- Form validations (name, email, phone, message)
- Loading and success/error states
- Postman collection included

## Run locally
1. Install dependencies
```
npm install
```
2. Start dev server
```
npm run dev
```
3. Open http://localhost:5173

## Notes
- Tailwind v3 is used. If you get version errors, delete `node_modules` and retry `npm install`.
- If `vite` complains about ESM, use Node 18+ and ensure `vite.config.mjs` exists (it does).
- Replace or adjust styles as needed to better match the original Figma.

## Postman
`postman_collection.json` is included in the project root.

