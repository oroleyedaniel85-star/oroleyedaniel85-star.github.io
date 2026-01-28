# Daniel Oroleye — Portfolio

This repo contains a static frontend and a small Node/Express backend to receive contact form submissions and forward them to email.

Live site (replace with your URL after deployment)

Contact info included:
- WhatsApp: 09012077040
- Phone: 08083608464
- Email: oroleyedaniel85@gmail.com

Contents
- index.html — frontend
- styles.css — frontend styles
- resume.pdf — add your CV here
- server/ — Express backend to receive contact messages and forward them to your email
- server/.env.example — environment variables example

Quick local run
1. Frontend: open `index.html` in a browser.
2. Backend:
   cd server
   cp .env.example .env
   (edit .env to set TARGET_EMAIL and either SENDGRID_API_KEY or SMTP_* values)
   npm install
   npm start

Deployment overview
- Frontend: GitHub Pages (if repo is named <your-github-username>.github.io) or host on Netlify/Vercel.
- Backend: Deploy to Render (recommended) or Railway/Heroku. Set environment variables in the service dashboard (do NOT put secrets in public files).
