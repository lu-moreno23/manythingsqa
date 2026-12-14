# Lucía Moreno — personal website

A single-page site: `index.html` plus `photo.jpg`. No build step.

## Editing
- Field notes, achievements, jobs, skills and "Off the clock" items are arrays in the `<script>` at the bottom of `index.html`. Add or edit an entry there.
- Colours are CSS variables at the top of the file (`--bg`, `--peach`, `--ink`, `--rose`, `--accent`, ...).
- Quick view link: add `#quick` to the end of the site address.

## Publishing on GitHub Pages
1. Create a public repository (for example `lucia-moreno-site`) and push these files to the `main` branch.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Settings → Pages → Custom domain: enter your domain and save. GitHub adds a `CNAME` file to the repo.
4. At your domain registrar, add DNS records:
   - Apex domain (example.com): four A records → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - www subdomain: a CNAME record → <your-github-username>.github.io
5. Once the DNS check passes, tick "Enforce HTTPS".
