# Kashif Hussain — Cloud & DevOps Portfolio

A responsive personal portfolio website showcasing Cloud, DevOps, Kubernetes, Terraform, and full-stack software engineering projects, skills, and experience.

## Project Preview

### Hero / Homepage
![Portfolio Homepage](docs/screenshots/homepage.png)

### Skills Section
![Portfolio Skills](docs/screenshots/skills.png)

### Projects Section
![Portfolio Projects](docs/screenshots/projects.png)

### Contact Section
![Portfolio Contact](docs/screenshots/contact.png)

## Features

- **Responsive Single-Page Layout**: Sections for Home, About, Skills, Projects, Experience, and Contact.
- **Interactive Navigation**: Smooth scrolling and active section highlighting via vanilla JavaScript.
- **Modern UI Styling**: Custom CSS with grid background effects, typography (`Inter`, `Outfit`, `JetBrains Mono`), and dark theme styling.
- **Zero Build Dependencies**: Pure static HTML, CSS, and JavaScript—ready to host on GitHub Pages, Netlify, Vercel, or any static web server.

## Technology Stack

- **Markup**: HTML5
- **Styling**: CSS3 (Custom Properties, Flexbox, Grid)
- **Scripting**: Vanilla JavaScript (`script.js`)
- **Fonts**: Google Fonts (`Inter`, `Outfit`, `JetBrains Mono`)

## Project Structure

```text
Portfolio/
├── docs/
│   └── screenshots/
│       └── homepage.png
├── index.html
├── script.js
├── style.css
└── README.md
```

## Running Locally

Clone the repository and serve it with any static file server:

```bash
git clone https://github.com/kashifhm333/portfolio.git
cd portfolio
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Future Improvements

- Add a contact form backend integration (e.g., Formspree or serverless function).
- Add automated Lighthouse CI checks in GitHub Actions.

