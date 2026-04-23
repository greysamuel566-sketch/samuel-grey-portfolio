# Portfolio Website

Clean, modern portfolio site for AI automation freelance work.

## Deploy to GitHub Pages

### Step 1: Create a GitHub Repository

```bash
# In your portfolio directory
git init
git add .
git commit -m "Initial portfolio commit"
```

### Step 2: Create Repo on GitHub

1. Go to github.com/new
2. Create a repository (e.g., `yourusername/portfolio` or `yourusername.ai`)
3. **Don't** initialize it with README/.gitignore
4. Copy the remote URL

### Step 3: Push to GitHub

```bash
git remote add origin https://github.com/YOURUSERNAME/REPO_NAME.git
git branch -M main
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to your repo **Settings** → **Pages**
2. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
3. Click **Save**

Your site will be live at: `https://YOURUSERNAME.github.io/REPO_NAME/`

### Optional: Add Custom Domain

1. Buy a domain (e.g., `greyautomation.ai` from Namecheap, Porkbun, etc.)
2. In GitHub Pages settings, add your custom domain
3. Update DNS records at your domain registrar:
   - **A record**: `185.199.108.153` (GitHub Pages IP)
   - **CNAME**: `yourusername.github.io`

GitHub will auto-provision SSL after DNS propagates (usually 5-30 mins).

---

## Customize Before Deploying

**Edit `index.html`:**

1. **Hero section** — Update the tagline if needed
2. **Services** — Adjust pricing/descriptions to match your offers
3. **Case Studies** — Add more projects as you complete them
4. **Contact section** — Replace placeholder links:
   ```html
   <a href="mailto:your-email@example.com">Email</a>
   <a href="https://linkedin.com/in/yourprofile">LinkedIn</a>
   <a href="https://twitter.com/yourhandle">Twitter/X</a>
   <a href="https://github.com/yourusername">GitHub</a>
   ```

---

## Tech Stack

- **Hosting:** GitHub Pages (free, fast, reliable)
- **Styling:** Vanilla CSS (no framework, no build step)
- **Design:** Dark theme, monospace fonts, accent green (#00ff88)
- **Responsive:** Mobile-friendly out of the box

---

## Why This Design?

- **Fast** — No JavaScript, no framework, instant load
- **Credible** — Shows you can actually code (important for automation work)
- **Clean** — Focus on results, not flash
- **Easy to update** — Just edit HTML and push

---

## Future Enhancements

- Add a `/projects` page with more detailed case studies
- Add a simple contact form (use Formspree or Netlify Forms)
- Add a blog section for automation tutorials (SEO + authority building)
- Add testimonials as you get client wins
