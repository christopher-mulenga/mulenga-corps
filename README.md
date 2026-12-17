# Mulenga Corps Website

A responsive, multi-page website for **Mulenga Corps**, a Lusaka-based library, culture and skills development centre serving people with visual impairments in Zambia.

The website presents the organisation, its departments, programme activities, articles and ways to make contact or get involved. It is built as a static front-end project using HTML, CSS and vanilla JavaScript.

**Repository:** https://github.com/christopher-mulenga/mulenga-corps

**Live website:** https://christopher-mulenga.github.io/mulenga-corps/index.html

---

## Project overview

The site communicates Mulenga Corps' work in accessible literacy, Braille and audio transcription, community broadcasting, rehabilitation, vocational skills development and community outreach. Its visual identity uses a deep blue and warm brown palette, with editorial-style headings, image-led sections and consistent page layouts.

The project is organised as six linked pages supported by one shared stylesheet, one JavaScript file and a central image directory.

## Website pages

| Page | File | Purpose |
|---|---|---|
| Home | `index.html` | Introduction, impact figures, department highlights, programme previews and calls to action |
| About | `about.html` | Organisational background, vision, mission, objectives, milestones and governance |
| Services | `services.html` | Overview of the organisation's eight departments |
| Portfolio | `portfolio.html` | Image gallery showing programmes and activities, with a lightbox |
| Articles | `articles.html` | Editorial content on Braille literacy, inclusive broadcasting and skills development |
| Contact | `contact.html` | Contact information, message form and partnership opportunities |

## Departments represented

The Services page describes these areas of work:

1. Projects and Business Development
2. Radio Station
3. Rehabilitation and Skills Development
4. Transcription and Library Services
5. Human Resource and Administration
6. Finance
7. Braille Production and Publishing
8. Community Outreach and Culture

## Features

- Six connected pages with consistent navigation and footer elements.
- Responsive layouts for desktop, tablet and mobile screen sizes.
- Mobile navigation menu with open and close behaviour.
- Current-page navigation indication.
- Smooth scrolling for in-page links.
- Scroll-triggered reveal effects.
- Header styling that changes when the visitor scrolls.
- Portfolio image lightbox with previous/next controls and keyboard support.
- Floating WhatsApp contact link and back-to-top control.
- Contact form with required-field and email validation.
- Lazy-loaded images with a visual loading transition.
- Semantic page landmarks, skip-to-content links, descriptive image text and accessible labels on interactive controls.
- Reduced-motion styling for visitors who request less animation.

## Technology

| Technology | Use |
|---|---|
| HTML5 | Page structure, content and semantic elements |
| CSS3 | Visual design, responsive layouts, animation and design tokens |
| Vanilla JavaScript (ES6+) | Navigation, scrolling, lightbox, form validation and interface behaviour |
| CSS Grid and Flexbox | Responsive page and component layouts |
| Intersection Observer API | Scroll-reveal effects |
| Fetch API | Asynchronous contact-form submission |
| Google Fonts | Web typography |
| Font Awesome | Interface and section icons |
| Formspree | Intended contact-form processing service |
| Git and GitHub | Source control and repository hosting |

There is no front-end framework, package manager or build step required by the current source files.

## Repository structure

```text
mulenga-corps/
├── index.html
├── about.html
├── services.html
├── portfolio.html
├── articles.html
├── contact.html
├── README.md
├── assets/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
└── images/
    ├── logo and icon assets
    ├── organisation and programme photographs
    └── portfolio and department images
```

### Main source files

- **`assets/css/style.css`** contains the shared design system, component styles, responsive breakpoints and reduced-motion rules.
- **`assets/js/main.js`** contains the site-wide interactive behaviour, including the mobile menu, active navigation, smooth scrolling, reveal effects, image lightbox, contact-form handling and back-to-top button.
- **`images/`** stores the visual assets referenced by the HTML pages. The directory also contains the editable Illustrator logo artwork.

## Design system

The stylesheet defines reusable CSS custom properties in its `:root` block. The main brand colours are:

| Colour | Value | Role |
|---|---|---|
| Deep blue | `#0A3D62` | Primary brand colour |
| Dark blue | `#072B46` | Dark backgrounds and contrast |
| Warm brown | `#8B5A2B` | Secondary brand accent |
| Blue tint | `#E7EEF3` | Light blue surfaces |
| Brown tint | `#F1E7DB` | Warm supporting surfaces |
| Off-white | `#F7F4EE` | Page background |
| Main text | `#211C17` | Primary text |

The layout uses a centred content container, reusable spacing and typography tokens, card components and responsive CSS Grid/Flexbox patterns. Media queries are defined at 1024px, 900px, 760px and 520px, alongside a reduced-motion preference rule.

## Accessibility considerations

Accessibility is a central consideration for a website representing services for people with visual impairments. The current implementation includes:

- A skip link to the main content on each page.
- Semantic HTML landmarks and labelled navigation.
- Descriptive alternative text for informative images.
- Accessible names for icon-only controls.
- Keyboard controls for the portfolio lightbox, including Escape and arrow keys.
- Form labels and inline validation feedback.
- A live status region for contact-form messages.
- A reduced-motion media query.

These measures provide a foundation, but they do not replace testing with keyboard-only navigation, screen readers, browser zoom and users with different access needs. Accessibility should be reviewed as the content and interface evolve.

## Contact form configuration

The contact form is located in `contact.html` and its validation and submission logic is in `assets/js/main.js`.

The contact form is configured to submit to the following Formspree endpoint:

```text
https://formspree.io/f/xjyrodlp
```

The endpoint is present in `contact.html`. A successful delivery has not been independently verified, so submit a test message and confirm that it appears in the Formspree dashboard and reaches the configured recipient email.

## Running the website locally

The project is static and does not require compilation.

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Start a local web server using the VS Code Live Server extension, or run Python from the project directory:

   ```powershell
   py -m http.server 8000
   ```

4. Open `http://localhost:8000` in a browser.
5. Start with `index.html` and test the navigation, page links, image lightbox and contact form.

Opening the HTML files directly may work for basic viewing, but a local web server provides a more consistent testing environment.

## Before deployment

- Configure and test the Formspree endpoint.
- Check that every image path resolves and that images have suitable alternative text.
- Test all six pages at mobile, tablet and desktop widths.
- Verify navigation, anchor links, WhatsApp links and telephone/email links.
- Test the lightbox with mouse and keyboard.
- Review the contact details and organisational information for accuracy.
- Run an accessibility review with keyboard navigation and a screen reader.
- Confirm that the hosting provider serves the site from the intended branch and directory.

## Project status

The repository contains the static website source and its referenced image assets. The README describes the implementation visible in the current `main` branch; it does not claim that deployment, form delivery or a full accessibility audit has been completed.

## Copyright

The website footer identifies the content as © 2026 Mulenga Corps. All rights reserved. Unless permission or a separate licence is provided, do not assume that the website's text, branding, photographs or other assets are available for reuse.

---

**Maintainer:** Christopher Mulenga  
**Repository:** [christopher-mulenga/mulenga-corps](https://github.com/christopher-mulenga/mulenga-corps)
