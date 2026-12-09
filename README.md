# Hyunsik Chae — Academic website

A standalone, responsive static academic homepage. No Jekyll, Node.js, or build step is required.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a new empty public repository named `academic-website` on GitHub (do not initialize it with a README).
2. Extract the ZIP and open a terminal in the extracted `academic-website` directory. Run:

```sh
git init
git add .
git commit -m "Create academic website"
git branch -M main
git remote add origin https://github.com/hs-chae/academic-website.git
git push -u origin main
```

3. In the new GitHub repository, open **Settings → Pages**, choose **Deploy from a branch**, then choose `main` and `/ (root)`, and save.
4. Once Pages finishes deploying, the new site should be available at `https://hs-chae.github.io/academic-website/`. Your original site remains untouched. If you use another repository name, substitute it in the Git remote and URL.

## Edit the site

- `index.html`: biography, publications, projects, education, teaching, and links.
- `style.css`: colors, typography, layout, and responsive design.
- `Hyunsik_Chae_CV.pdf`: updated academic CV; replace with a new PDF under the same filename when needed.
- `.nojekyll`: tells GitHub Pages to serve the static files directly.

## Profile photo

`assets/img/pic.jpg` is the photo from the old site (`https://hs-chae.github.io/assets/img/pic.png`, 1210x1018), scaled to 435x366 (twice the 183 px display height) and saved as a 20 KB JPEG. The page no longer loads anything from the old site.

## Content notes

- SNU master's: 2023–Fall 2025; UCLA Ph.D.: Fall 2025–present.
- SNU advisor retained; no UCLA advisor listed.
- Author lists have uniform styling; no special bolding of the site owner's name.
- The email address is obfuscated.
- The included CV retains the original homepage URL; update it if the new site becomes the primary homepage.
- Review publication and external links, especially the Principia PDF and DMLR venue details.
