# 🚀 Vinay Yadav — Personal Portfolio

> AI/ML Engineer & Web Developer

[![Live Site](https://img.shields.io/badge/Live%20Site-Visit-00e87a?style=for-the-badge&logo=github)](https://vinay-yadav25.github.io/My-Portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-Vinay--Yadav25-181717?style=for-the-badge&logo=github)](https://github.com/Vinay-Yadav25)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/vinay-yadav-25vy/)
![EmailJS](https://img.shields.io/badge/Email-EmailJS-orange?style=for-the-badge)

## Overview

A responsive personal portfolio showcasing my AI/ML, web and mobile development projects, technical skills and professional profile. Built with vanilla web technologies and hosted on GitHub Pages, with a client-side EmailJS contact form connected to Gmail.

## Features

- Animated introduction and rotating professional roles.
- Interactive Canvas background with cursor-reactive dots, pulses and click effects.
- Scroll-triggered animations, animated skill badges and a frosted-glass navigation bar.
- Responsive navigation and layouts for desktop, tablet and mobile.
- Project cards with repository links, demo links and screenshots where available.
- Admin interface for managing portfolio content, with browser-local persistence.
- EmailJS contact form with sending feedback, duplicate submission prevention, error handling and a success popup.
- SEO metadata and social sharing tags.

## Featured projects

| Project | Technologies | Repository |
|---|---|---|
| AI Plagiarism Detection | Python, FastAPI, Machine Learning | [View project](https://github.com/Vinay-Yadav25/AI-Plagiarism-Detection-Tool) |
| Myolix — Personalized AI Workout App | Flutter, PHP, MySQL | [View project](https://github.com/Vinay-Yadav25/Personalized-AI-Workout-App-Myolix) |
| AI Helmet Detection | YOLOv8, Computer Vision, Streamlit | [View project](https://github.com/Vinay-Yadav25/AI-Based-Helmet-Detection) |

## Technology stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3, Grid, Flexbox, animations |
| Interactivity | Vanilla JavaScript, Canvas API, IntersectionObserver |
| Typography | Inter, Space Grotesk (Google Fonts) |
| Typewriter | Typed.js |
| Local persistence | Browser localStorage |
| Contact form | EmailJS Browser SDK v4 |
| Email service | Gmail via EmailJS |
| Hosting | GitHub Pages |
| Version control | Git and GitHub |

## Project structure

Key files and directories:

```text
My-Portfolio/
├── index.html       # Main portfolio and contact form
├── style.css        # Layout, responsive styles and animations
├── script.js        # Portfolio interactions and EmailJS integration
├── admin.html       # Admin interface
├── admin.js         # Admin logic
├── assets/          # Images, icons and other media
└── README.md        # Documentation
```

## Getting started

```bash
git clone https://github.com/Vinay-Yadav25/My-Portfolio.git
cd My-Portfolio
```

Open the folder in VS Code and launch `index.html` using the Live Server extension. No package installation or build step is required. An internet connection is needed for external libraries and email submission.

## Contact form — EmailJS

EmailJS replaces the previous FormSubmit integration. The portfolio sends form data through the EmailJS browser SDK without requiring a separate PHP server or database.

```mermaid
flowchart TD
    A[Visitor submits contact form] --> B[Disable button and show Sending]
    B --> C[EmailJS sendForm]
    C --> D{API result}
    D -->|Success| E[Reset form and show success popup]
    D -->|Error| F[Display error and retain input]
    C --> G[Gmail delivery]
    E --> H[Restore button]
    F --> H
```

### Configure your own EmailJS account

1. Create an account at [EmailJS](https://www.emailjs.com/).
2. Connect a Gmail service in Email Services.
3. Create a contact email template with variables `{{name}}`, `{{email}}` and `{{comment}}`.
4. Set the recipient to your own email address, use the default sender address and set Reply To to `{{email}}`.
5. Copy your Service ID, Template ID and Public Key into `script.js`:

```javascript
const SERVICE_ID = "YOUR_SERVICE_ID";
const TEMPLATE_ID = "YOUR_TEMPLATE_ID";
const PUBLIC_KEY = "YOUR_PUBLIC_KEY";
```

The browser SDK must load before the portfolio script in `index.html`:

```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
<script src="script.js"></script>
```

The form uses the ID `contact-form` and input names `name`, `email` and `comment`. Keep these synchronized with the template. The submission handler uses:

```javascript
await emailjs.sendForm(SERVICE_ID, TEMPLATE_ID, form, {
  publicKey: PUBLIC_KEY
});
```

The existing handler manages validation through required fields, submission feedback, error reporting and the success popup. FormSubmit-specific action URLs and hidden fields are no longer needed.

### Observed performance

| Service | Local API response time | Result |
|---|---:|---|
| FormSubmit | 30.94 seconds | HTTP 500 |
| FormSubmit | Approximately 78–90 seconds | HTTP 200 |
| EmailJS | 1.46 seconds | HTTP 200 |

The EmailJS test was approximately 62 times faster than the slowest successful FormSubmit test. These are individual local measurements, not a benchmark or guarantee of future response times. API confirmation and actual inbox delivery are separate; production delivery should be tested independently.

### Security and spam protection

- Use only the EmailJS public key in browser code; never expose private keys, Gmail passwords or OAuth tokens.
- Configure allowed origins and CAPTCHA where supported by your EmailJS plan, and monitor usage limits.
- Keep the recipient fixed in the EmailJS template rather than accepting it from visitors.
- Browser-local admin controls are not server-side authentication. Do not store sensitive data or private credentials in localStorage or public source files.

## Customization and project links

Edit personal details, social links and contact information in `index.html`. Update project defaults in `script.js` and any saved admin data as needed.

The portfolio restores missing demo links and screenshots from matching default project records. Existing browser-local data can override defaults, so verify stored project URLs when changes do not appear. In particular, Myolix should link to its project repository rather than the GitHub profile.

Use relative asset paths for files hosted within the repository and valid absolute HTTPS URLs for external demos. Avoid placeholder `#` links for published demos. GitHub Pages hosts static files; projects requiring Python, PHP or database backends must be deployed separately.

## Deployment

Push changes to the repository:

```bash
git add index.html script.js README.md
git commit -m "Update portfolio and EmailJS contact form"
git push origin main
```

In GitHub repository Settings → Pages, configure deployment from the appropriate branch and folder (for a root-based deployment, `main` and `/ (root)`). Once deployed, visit the live site, hard-refresh and verify project links, screenshots and the contact form. If using an EmailJS origin allowlist, include `https://vinay-yadav25.github.io` and the local development origin as appropriate.

## Acknowledgements

- [EmailJS](https://www.emailjs.com/) — contact form delivery
- [Typed.js](https://github.com/mattboldt/typed.js/) — typewriter animation
- [Google Fonts](https://fonts.google.com/) — typography
- [GitHub Pages](https://pages.github.com/) — static hosting

## Author

**Vinay Yadav** — AI/ML Engineer & Web Developer

[Live portfolio](https://vinay-yadav25.github.io/My-Portfolio/) · [GitHub](https://github.com/Vinay-Yadav25) · [LinkedIn](https://www.linkedin.com/in/vinay-yadav-25vy/)

---

<p align="center">Built with 💚 by Vinay Yadav</p>
