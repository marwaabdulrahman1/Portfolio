# Marwa Abdulrahman – Portfolio website

Plain HTML, CSS and JavaScript. No build step and no frameworks: open `index.html` in a browser to see it.

## Folder structure

```
index.html                  The one-page portfolio (hero, experience, projects, skills, education, contact)
projects/                   One page per project, with screenshots and details
  iot-security.html
  restaurant-pos.html
  elora-ecommerce.html
  revitalizing-lebanon.html
  data-analysis.html
  atelier-evora.html
  curtains-management.html
  pizza-menu.html
css/style.css               All styles. Colors and font sizes are set at the top (--primary, --t-h 16pt, --t-sub 14pt, --t-body 12pt)
js/main.js                  Timeline animation, project search and filters, skill links, counters, section menus,
                            reading progress bar, back-to-top button, screenshot viewer and the contact form
assets/
  Marwa_Abdulrahman_CV.pdf  The CV behind every "Download CV" button
  favicon.svg               Browser tab icon
  projects/<project>/       Put each project's screenshots here
```

## Adding screenshots

1. Open the project's folder, for example `assets/projects/restaurant-pos/`.
2. Name your images `1.jpg`, `2.jpg`, `3.jpg` and so on. `.png`, `.webp` and `.jpeg` also work.
   The file `ADD-SCREENSHOTS-HERE.txt` in each folder lists which screen each number is for.
3. Refresh the page. The placeholder is replaced automatically, and clicking a screenshot opens it full size.

To change a caption, or add more screenshots, edit the `<figure class="shot">` blocks in that project's page.
Copy one block and change the number and the caption text.

Optional: add `cover.jpg` to a project folder to show a real screenshot on the home page card instead of
the illustration.

## Adding GitHub or demo links to a project

Each project page has a commented-out block under the title:

```html
<!-- Add links to a live demo or the source code here ...
<div class="links"> ... </div>
-->
```

Delete the `<!--` and `-->` lines, put in your real links, and remove any button you don't need.

## Changing the main color

Open `css/style.css` and change `--primary` (and `--deep`, used by the contact section) near the top of the file.

## Editing text

All text is in the HTML files. Search for the sentence you want to change and edit it directly.
If you replace the CV, keep the same file name (`assets/Marwa_Abdulrahman_CV.pdf`) so the buttons keep working.

## Putting it online for free

**GitHub Pages**
1. Create a repository (for example `marwa-portfolio`) and upload all these files, keeping the folders.
2. In the repository go to Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Your site will be live at `https://<your-username>.github.io/marwa-portfolio/` after a minute or two.

**Netlify**
Go to app.netlify.com/drop and drag this whole folder onto the page.
