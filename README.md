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

The form submits directly to Formspree. Create a form in your Formspree account, set its notification recipient to `santhoshrvs26@gmail.com`, and verify that email address. Copy the form endpoint, then create `.env.local` in the project root for local development:

```env
VITE_FORMSPREE_ENDPOINT=https://formspree.io/f/your-form-id
```

Restart the Vite dev server after changing the environment file. Do not commit `.env.local`; the endpoint example is in `.env.example`.

For the deployed site, add a repository Actions variable named `VITE_FORMSPREE_ENDPOINT` under **Settings → Secrets and variables → Actions → Variables**. Set its value to the same Formspree endpoint. The deploy workflow passes that variable into the production build. Re-run the workflow or push a commit after adding it.

## Deployment

Build the site with `npm run build` and publish the generated `dist/` directory. The existing `CNAME` file is retained for the portfolio's custom domain.
