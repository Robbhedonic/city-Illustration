# Empire State

Illustration made with **HTML and CSS (Sass)**: sky, clouds, sun, UFO, city, traffic on the streets, sea with fish, and land strips. Responsive with animations.

## Live view

Once you push the repository to GitHub and enable GitHub Pages, the page will be available at:

**`https://<your-username>.github.io/<repo-name>/`**

For example, if your username is `jane` and the repo is named `empire-state`:
**https://jane.github.io/empire-state/**

## How to upload to GitHub and publish

1. **Create a new repository** at [github.com](https://github.com/new):
   - Name: e.g. `empire-state`
   - Public
   - Do not check "Add a README" (you already have one)

2. **Push the project** (in the terminal, from the project folder):

   ```bash
   git init
   git add .
   git commit -m "Empire State: CSS illustration"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/empire-state.git
   git push -u origin main
   ```

   Replace `YOUR-USERNAME` and `empire-state` with your GitHub username and repo name.

3. **Enable GitHub Pages**:
   - In the repo: **Settings** → **Pages**
   - Under **Source**, choose **Deploy from a branch**
   - Branch: **main**, folder **/ (root)**
   - Save. In 1–2 minutes the site will be live at the URL above.

## Local development

- Open `index.html` or `empire.html` in your browser.
- If you change any `.scss` files, compile the CSS:

  ```bash
  npx sass styles/style.scss styles/style.css
  ```

  Then commit `styles/style.css` again if you want the published version to update.

## Structure

- `index.html` / `empire.html` — main page
- `styles/style.scss` — SCSS entry (imports partials)
- `styles/_mainempire.scss` — main styles
- `styles/_empirev.scss` — variables
- `styles/style.css` — compiled CSS (used by GitHub Pages)
