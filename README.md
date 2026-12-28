# Morrow Studio — Simple Static Website

**Codveda Technologies · Web Development · Level 1, Task 1**  
Intern: Zhir Araz Kamal

## Quick walkthrough

Open `index.html`, follow About and Contact, then return home using the studio logo. The email link opens a draft in your mail app. At 320px, the About photo should stay inside the text column. At 768px, the circular stamp should stay inside the viewport.


A three-page, responsive static website created for **Level 1 — Task 1: Build a Simple Static Website**.

Morrow Studio is a fictional independent creative studio. The concept provides a consistent subject and visual identity across the Home, About, and Contact pages.

## Project objectives

- Build multiple pages with semantic HTML.
- Style the pages with one shared CSS stylesheet.
- Include a consistent navigation bar, imagery, and footer.
- Support desktop, tablet, and mobile screen sizes with CSS media queries.
- Keep the project lightweight: no framework, package manager, build step, or JavaScript dependency.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Homepage, introduction, services, and call to action |
| `about.html` | Studio introduction, approach, and guiding principles |
| `contact.html` | Contact details and email link |

## Project structure

```text
Simple-Static-Website/
├── index.html
├── about.html
├── contact.html
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── images/
│       └── favicon.svg
└── README.md
```

## Requirements

- A modern web browser.
- A code editor (Visual Studio Code is suitable).
- Internet access to load the externally hosted Unsplash photographs and Google Fonts. The pages and local stylesheet are otherwise static files.

## Run locally

### Option 1 — Open directly

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html`, or open it in your browser.
4. Use the navigation links to visit About and Contact.

### Option 2 — Use Visual Studio Code

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.
5. Visit the local address shown by the extension.

No `npm install`, compilation, or build command is required.

## Implementation notes

- All three pages share `assets/css/styles.css`.
- Navigation links identify the current page using `aria-current="page"`.
- Semantic landmarks, descriptive page titles, meta descriptions, image alternative text, and a skip link support usability and accessibility.
- Layout changes are handled with CSS media queries.
- Reduced-motion preferences are respected.
- The contact action opens the visitor's default email application. This static project does not include a server-side contact form or send/store messages.
- The studio, its contact details, and its copy are fictional demonstration content.

## Verification checklist

- [ ] Open each page and confirm it loads without missing local assets.
- [ ] Navigate between Home, About, and Contact from every page.
- [ ] Confirm the current navigation item is identified on each page.
- [ ] Resize the browser to desktop, tablet, and mobile widths.
- [ ] Confirm images retain their proportions and do not overflow.
- [ ] Test keyboard navigation and the skip link.
- [ ] Confirm the email link opens a mail application.
- [ ] Check the browser console for errors.

## Technologies

- HTML5
- CSS3 (Flexbox, Grid, custom properties, media queries)
- SVG favicon

## Image and font credits

Photographs are loaded from Unsplash image URLs. Typography uses DM Sans and Manrope from Google Fonts. These external resources require an internet connection.

---

**Task:** Codveda Internship — Level 1 (Basic), Task 1: Build a Simple Static Website.
