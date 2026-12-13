# Creative Full-stack Developer Portfolio

A colorful, dark, multi-page personal portfolio built with plain HTML, CSS and JavaScript. It is designed to deploy directly to **GitHub Pages for free**.

## Pages
- Home
- About
- Projects (with category filters)
- Skills
- Experience
- Resume
- Contact (opens the visitor's email app using `mailto:`)

## Deploy free with GitHub Pages
1. Create a free GitHub account if you don't already have one.
2. Create a new **public** repository. For a personal site, name it `YOUR-USERNAME.github.io`. Or use any repository name for a project site.
3. Upload all files and folders from this project to the repository's root. Make sure `index.html` is at the root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait a few minutes. Your site will appear at `https://YOUR-USERNAME.github.io/` (personal repo) or `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` (project repo).

No paid GitHub plan, server, build step or package installation is required.

## Personalize before publishing
Search the files for `Your Name`, `YOUR NAME`, `hello@example.com`, `yourusername`, and placeholder content. Replace them with your details.

### Resume PDF
Put your real resume PDF at `assets/files/resume.pdf`. The Resume page already links to this exact path. Create the `assets/files` folder if needed.

### Profile image
The About page currently uses a stylized placeholder. Replace the `.portrait-placeholder` block in `about.html` with:
`<img class="profile-photo" src="assets/images/profile.jpg" alt="Your Name">`
Then add your image to `assets/images/profile.jpg` and add suitable styling in `assets/css/style.css`.

### Projects
Edit the sample cards in `projects.html`. Replace titles, descriptions, technologies, demo URLs and GitHub URLs with real project details. Remove any sample project you do not want to show.

### Contact form limitation
GitHub Pages hosts static files only; it does not run server-side code. This starter uses a `mailto:` form, which opens the visitor's default email application. Replace `hello@example.com` in `contact.html` and `assets/js/main.js` with your real email. If you want form submissions without visitors opening email, connect a third-party form service; check its free-tier limits and privacy terms.

## Local preview
Open `index.html` in a browser. For a more reliable preview, use VS Code's Live Server extension.

## Notes
- Fonts are loaded from Google Fonts; system fallbacks are included.
- All page navigation uses relative paths, so it works on GitHub Pages project URLs.
- Keep `index.html` in the repository root.
