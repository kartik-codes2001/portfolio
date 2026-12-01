# Shrikant Lanjulkar — Portfolio Website

A static, single-page portfolio site (HTML + CSS + vanilla JavaScript). It has no build step and no dependencies.

```
portfolio/
├── index.html          ← the whole site (styles + scripts inside)
├── assets/
│   └── profile.jpg     ← professional portrait
└── README.md
```

**Preview locally:** double-click `index.html`, or in VS Code right-click it and choose **Open with Live Server**.

---

## Deploy for free: pick any ONE option

### Option 1: GitHub Pages (recommended, gives you `yourname.github.io`)

1. Sign in at https://github.com (create a free account if you need one).
2. Click **+ → New repository**.
   - Name it `<your-github-username>.github.io` to get the root URL, e.g. `shrikantl.github.io`.
     Any other name, e.g. `portfolio`, gives you `username.github.io/portfolio`.
   - Make it **Public** and click **Create repository**.
3. Upload the files:
   - **Easy way:** click **uploading an existing file**, drag in `index.html` and the `assets` folder, then click **Commit changes**.
   - **Git way:**
     ```bash
     cd portfolio
     git init
     git add .
     git commit -m "Initial portfolio"
     git branch -M main
     git remote add origin https://github.com/<username>/<username>.github.io.git
     git push -u origin main
     ```
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main / (root)**, and click **Save**.
5. Wait 1–2 minutes and open `https://<username>.github.io`. 🎉

To update the site later, edit the files and commit or push again. The site redeploys automatically.

### Option 2: Netlify Drop (fastest, about 30 seconds, no Git)

1. Go to https://app.netlify.com/drop and sign up free with GitHub or email.
2. Drag the whole **portfolio** folder onto the page.
3. You get a live URL straight away, like `random-name.netlify.app`.
4. To rename it, go to **Site configuration → Change site name**, e.g. `shrikant-lanjulkar.netlify.app`.

### Option 3: Vercel

1. Push the folder to a GitHub repo (see Option 1, steps 1–3).
2. Go to https://vercel.com, sign in with GitHub, click **Add New → Project**, and import the repo.
3. Framework preset: **Other**. Leave the build command empty. Click **Deploy**.
4. The live URL looks like `portfolio-xyz.vercel.app`. Every push to `main` redeploys.

### Option 4: Cloudflare Pages

1. Go to https://pages.cloudflare.com and choose **Create a project**.
2. Pick **Upload assets** (drag the folder in) or **Connect to Git**.
3. Live at `your-project.pages.dev`.

---

## Optional: custom domain (e.g. `shrikantlanjulkar.in`)
1. Buy a domain from a registrar such as GoDaddy, Hostinger, Namecheap or BigRock (`.in` costs about ₹500–800 a year).
2. **GitHub Pages:** go to Settings → Pages → Custom domain and enter it. Then at your registrar add 4 `A` records pointing to
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, plus a `CNAME` record for `www` pointing to `<username>.github.io`. Tick **Enforce HTTPS**.
3. **Netlify / Vercel:** go to Domains → Add domain and follow the DNS records they show you.

## Customising
- **Text and content:** edit `index.html`. Sections are marked `id="about"`, `id="skills"`, `id="experience"` and so on.
- **Colours:** change the variables at the top of the `<style>` block (`--accent`, `--bg`, …).
- **Photo:** replace `assets/profile.jpg` with a 4:5 portrait (about 640×800 px).
- **Typing animation roles:** edit the `roles` array in the `<script>` at the bottom.
- **Resume download button (optional):** put `resume.pdf` in `assets/` and add
  `<a href="assets/resume.pdf" class="btn ghost" download>Download CV</a>` inside the `.btns` div.
