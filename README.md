# Morrow Print Studio

**Codveda Technologies · Web Development · Level 1, Task 1**  
Build a Simple Static Website · [Zhir Araz Kamal](https://github.com/Zhir-Error)

Morrow is a fictional print studio in Sulaymaniyah, Iraqi Kurdistan. Its first collection, *Close to home*, follows three familiar sights from the region. Visitors can enlarge a poster, read the story behind it and start an email enquiry about that exact print.

[Download the project](https://github.com/Zhir-Error/Simple-Static-Website/archive/refs/heads/main.zip) · [Task objectives](#task-objectives) · [Review the site](#review-the-site)

![Morrow homepage showing the three prints in the Close to home collection](docs/preview.jpg)

## Run locally

1. Download the ZIP above and extract the entire folder.
2. Open `index.html` in a browser. Keep the `assets` folder beside the HTML files.

The site runs offline with HTML and CSS alone. No package installation, build command or server is required.

## Task objectives

| Objective | Implementation | Where to look |
| --- | --- | --- |
| Build multiple pages | Prints introduces the collection, About explains the studio’s process, and Contact lists enquiries by print. | [Home](index.html) · [About](about.html) · [Contact](contact.html) |
| Structure with HTML and style with CSS | Each page uses a header, navigation, main content and footer. One stylesheet controls the type, spacing and layout. | [Shared stylesheet](assets/css/styles.css) |
| Include navigation, images and a footer | The studio mark links home. Each thumbnail opens a full-size SVG, and the footer returns to the print index. | [Image assets](assets/images) |
| Adapt to different screens | CSS Grid arranges the prints. Media queries adjust spacing at 900px and stack the gallery in one column at 700px and below. | [Responsive rules](assets/css/styles.css) |

## The collection

| [Azmar at dusk](assets/images/azmar.svg) | [Late August](assets/images/fig.svg) | [First catch](assets/images/dukan.svg) |
| :---: | :---: | :---: |
| ![Sun behind Mount Azmar](assets/images/azmar.svg) | ![Figs on pink paper](assets/images/fig.svg) | ![Three striped fish from Lake Dukan](assets/images/dukan.svg) |

## Review the site

1. **Follow a print enquiry.** Under *Late August*, choose **Ask about this print**. The browser opens `contact.html#fig`. The matching link has `id="fig"`, so the CSS selector `.order a:target` highlights it without JavaScript.
2. **Check the email draft.** Select the highlighted print. A configured mail app opens with *Print enquiry — Late August* as the subject. The address `hello@example.com` is a placeholder. The website stores no messages and processes no orders.
3. **Check navigation.** Visit About, use the studio logo to return home, then try the footer’s **Print index** link using Tab and Enter.
4. **Check the layout.** Compare 1366px, 768px and 375px widths. At 375px, the prints should stack and all three pages should fit without horizontal scrolling.

---

[Level 1, Task 2 · Personal portfolio →](https://github.com/Zhir-Error/Portfolio-Webpage)
