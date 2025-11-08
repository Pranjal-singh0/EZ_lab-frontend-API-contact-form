# EZ Labs – Frontend Assignment (Single Page)

🚀 **Live Demo:** [https://ez-lab-frontend-api-contact-form.vercel.app/](https://ez-lab-frontend-api-contact-form.vercel.app/)

---

## What this project contains
- React + Vite + TailwindCSS single-page app
- Sections: Hero, About Team, About Us, Services, Portfolio, Contact Form
- Contact form integrated with the provided API:
  `POST https://vernanbackend.ezlab.in/api/contact-us/`
- Form validations (name, email, phone, message)
- Loading and success/error states
- Postman collection included

---

## Run locally
1. Install dependencies
   ```bash
   npm install
Start dev server

bash
Copy code
npm run dev
Open http://localhost:5173

Notes
Tailwind v3 is used. If you get version errors, delete node_modules and retry npm install.

If vite complains about ESM, use Node 18+ and ensure vite.config.mjs exists (it does).

Replace or adjust styles as needed to better match the original Figma.

Postman
postman_collection.json is included in the project root for testing the Contact API endpoint.

To test:

Import the collection into Postman

Use the POST method with body:

json
Copy code
{
  "name": "Test User",
  "email": "testuser@gmail.com",
  "phone": "9876543210",
  "message": "Testing contact form via Postman"
}
Deployment
This project is deployed live on Vercel:

🌐 Live URL: https://ez-lab-frontend-api-contact-form.vercel.app/
