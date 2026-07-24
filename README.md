# Ankit Kumar Singh — Portfolio

A premium, original portfolio site for an aspiring Investment Banking & Financial Analyst professional. Built with plain HTML5, CSS3, and JavaScript — no frameworks, no build step.

## Structure

```
Portfolio/
├── index.html
├── style.css
├── script.js
├── profile.jpg
├── Ankit_Kumar_Singh_Resume.pdf
└── README.md
```

All files sit in the root directory on purpose — no `css/`, `js/`, or `assets/` folders — so it works immediately on GitHub Pages with zero configuration.

## Deploying to GitHub Pages

1. Create a new GitHub repository.
2. Upload all the files above to the **root** of the repository (not inside a subfolder).
3. Go to **Settings → Pages**, set the source to the `main` branch and `/ (root)`, and save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Before you publish — 2 things to update

1. **LinkedIn & GitHub links**: your resume didn't include the actual URLs, so the LinkedIn/GitHub icons and contact links currently point to `#`. Open `index.html`, search for `href="#"` next to the LinkedIn/GitHub icons, and replace with your real profile URLs.
2. **Contact form**: it's a front-end-only form (no backend was requested), so submissions currently show a confirmation note rather than actually sending an email. If you'd like real submissions, connect it to a service like Formspree, EmailJS, or Getform — happy to help wire that up.

## Content

Every fact on this site — education, experience, projects, skills, and achievements — is pulled directly from the uploaded resume. Nothing has been invented; language has only been expanded for readability.

## Tech

- HTML5 / CSS3 / vanilla JavaScript
- [AOS](https://michalsnik.github.io/aos/) for scroll reveals
- [Typed.js](https://github.com/mattboldt/typed.js/) for the hero typing effect
- Custom canvas particle network (no external particle library dependency issues)
- [Font Awesome](https://fontawesome.com/) for icons
- Google Fonts: Playfair Display, Manrope, IBM Plex Mono
