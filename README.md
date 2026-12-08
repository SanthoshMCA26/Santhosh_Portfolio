# Santhosh M — Portfolio

A responsive personal portfolio built with React, Vite, and Tailwind CSS. The page uses Santhosh's existing copy, profile photo, and project previews with a dark violet, teal, coral, amber, and violet palette.

## Run locally

Requirements: Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

Vite prints the local URL after the server starts. To create and preview a production build:

```sh
npm run build
npm run preview
```

## Edit portfolio content

- Update the hero, about text, experience/education timeline, skills, project cards, and contact details in `src/App.jsx`.
- Replace images in `images/` and update the corresponding imports and project entries near the top of `src/App.jsx`.
- Update the title, description, social preview metadata, and font links in `index.html`.
- Adjust brand colors, spacing, and responsive styles in `src/index.css`.
- Replace the resume URL in the hero section when you have a new resume.

## Enable the contact form

The form submits directly to Formspree at `https://formspree.io/f/xoewvrvg`. Set the notification recipient for this form to `santhoshrvs26@gmail.com` in Formspree and verify that address.

For local development, copy `.env.example` to `.env.local`. The GitHub Pages workflow also passes the same public endpoint into the production build. If you replace the Formspree form, update the endpoint in `.env.example` and `.github/workflows/deploy.yml`.

Restart the Vite dev server after changing `.env.local`. Do not commit `.env.local`; it is ignored by Git.

## Deployment

Build the site with `npm run build` and publish the generated `dist/` directory. The existing `CNAME` file is retained for the portfolio's custom domain.
