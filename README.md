# Morrow Print Studio

A three-page site for a fictional print studio in Sulaymaniyah, Iraqi Kurdistan. The first collection, *Close to home*, pairs three posters with short stories about Azmar, the fig market and Lake Dukan.

![Morrow's print index](docs/preview.jpg)

## Run locally

Download the repository as a ZIP, extract it and open [index.html](index.html) in a browser. The artwork and styles are local. No installation, server or internet connection is needed.

## Walkthrough

1. Select a poster on the home page to open the full SVG. Use Back to return to the collection.
2. Follow **Ask about this print**. A fragment identifier brings the matching entry into view on [Contact](contact.html), where CSS highlights it with `:target`.
3. Select the print to open an email draft with its title in the subject. The example address is a placeholder. The site does not collect enquiries or process orders.
4. Visit [About](about.html) and follow the link back to the series.

## Layout and artwork

The pages share [one stylesheet](assets/css/styles.css). CSS Grid lays out the print collection and Flexbox aligns the captions and navigation. At 700px and below, prints stack in a single column. The SVG files in [assets/images](assets/images) contain the illustrations and paper texture.

To check the layout, resize each page from 320px to 1920px, navigate with Tab and confirm the posters remain visible when offline.

## Project

Zhir Araz Kamal · Codveda Technologies · Web Development Internship  
Level 1, Task 1 — Build a Simple Static Website
