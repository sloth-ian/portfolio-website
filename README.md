# portfolio-website
personal portfolio website to showcase my stuff

## the problem
The issue I am solving is a need to store my current and future projects somewhere, along with other things I want to showcase. I would like this because I want to (eventually) show off cool stuff I am working on, along with other things about myself.

## the solution
A personal website with modular capabilities so that I am able to add additional sections without breaking the main system. The focus of the website will be to showcase things. I believe this design would be considered a portfolio website.

## how it works
Currently, the website utilizes basic HTML elements to build sections, which can be used to hold individual blocks(projects, artwork, etc.). Within `index.html`, sections are made up of `<section>` elements, consisting of a heading and paragraph text. When the page loads, `script.js` reads each section into an array, where it then turns each section into a slice of a SVG wheel. Each slice is labeled by the `data-title` (or `<h2>` if `data-title` not applicable), and linked using the `id`. This allows the website to be more modular, as the adding a `<section id="...">` to `index.html` automatically adds a new slice to the SVG navigation wheel, without additional JS code.

![System Diagram](planning/System%20Diagram.drawio.png)

## tech stack
### Tools
#### Current (In-Use as of now):
- Structure: HTML - Core website processes (base code - text, links, etc.)
- Styling: CSS - Design usage (transitions, stylized buttons, etc.)
- Behavior: JavaScript - additional functions (working buttons, modular parts, etc.)
- Viewer Data: I don't store any consumer data for this (no logins or stuff)
- Website Data: Data is hardcoded into HTML (portfolio project/link data)
- Hosting: GitHub Pages or I might try using the school's provided webpage - Currently Github Pages.
- Coding Tools: VS Code, Git, browser dev tools

#### Future (Potential tools for future additions):
- Graphics: Canvas - animated background

### Libraries: 
#### Current (In-Use as of now):
- N/A: No additional libraries used as of now.

#### Future (Potential libraries for future additions):
- Audio: Howler.js - background music
- Spacing: Tailwind CSS
- Transitions: GSAP

## setup
necessary installs: web browser (Chrome, Firefox, Edge) + Git

### 1: Clone Repo
```bash
git clone https://github.com/sloth-ian/portfolio-website.git
cd portfolio-website
```

### 2: Run Code
Now you need to open index.html
- Mac: `open index.html`
- Windows: `start index.html`
- Linux: `xdg-open index.html`

### 3. Check that it works
You should see the wheel menu with seven slices (links, section1 to section6). If the page is blank, open the browser console (F12) and check for errors.

### example run
Open Page - Wheel appears - There should be 7 sections (links + placeholder sections 1-6)
Higlighting:
Mouse Inputs - Hover over a slice - slice should expand a little and brighten
Keyboard Inputs: Press `→` or `←` - highlight moves to the next or previous slice

Zoom In:
Right-click or press `e` - The wheel zooms into the bottom-left corner and spins the highlighted slice into view 
Press `→` or `←` while zoomed - The wheel turns one slice 
Click a slice or press `Enter` - The wheel is hidden and that section's content is shown
Press `Esc` or click "back" - Returns to the wheel menu 

### adding a new section (shows my awesome modular script)
Add this inside `<main>` in `index.html`:
```html
<section id="section7">
  <h2>section7</h2>
  <p>writing7</p>
</section>
```
Refresh the page. The wheel now has 8 slices, with no JavaScript changes.

![Example](planning/Example.png)

## mvp
Basic website with working links, able to easily slot in additional links

## schedule
- [ ] Animated Background
- [X] Circular Section Holder
- [X] Section Zoom in Feature
- [ ] Clean transition between pages

## roadmap
- [x] Project plan and system diagram
- [x] Basic HTML structure with placeholder sections
- [x] Base CSS styling
- [X] Modular System with Sections
- [X] Hidden Sections/Individual Pages
- [x] Section routing with the URL hash
- [x] Circular section menu generated from the HTML sections
- [x] Hover and keyboard highlighting
- [x] Zoom-in feature with wheel rotation
- [ ] Clean transitions between pages
- [ ] Animated background
- [ ] Background music
- [ ] Replace the placeholder sections with real content
- [ ] Dark mode