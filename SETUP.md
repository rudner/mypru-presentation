# Financial Building Blocks: website setup (GitHub Pages + your domain)

This folder is the whole website. Everything runs in the browser: there is no server or database, and client figures are never sent anywhere.

| File | What it is |
|---|---|
| `index.html` | The presentation (picker, Welcome, Building blocks, Priorities, Summary, Product library, Product matching, PDF and email draft). |
| `404.html` | Sends any wrong link back to the presentation. |
| `.nojekyll` | Tells GitHub to serve the files as they are. Keep it, even though it is empty. |
| `SETUP.md` | These instructions. |

---

## 1. Create a GitHub account
Go to https://github.com and sign up, or sign in if you already have an account.

## 2. Create a repository
1. Click **+** (top right) → **New repository**.
2. Name: for example `fbb-presentation`.
3. Choose **Public**. GitHub Pages is free on public repositories; a private one needs a paid plan.
4. Leave "Add a README" unticked → **Create repository**.

## 3. Upload the files

**Option A: in the browser (easiest)**
1. On the new repository page, click **uploading an existing file**.
2. Drag in `index.html`, `404.html`, `.nojekyll` and `SETUP.md`.
   - Windows Explorer hides `.nojekyll` unless View → Show → Hidden items is on.
3. Click **Commit changes**.

**Option B: with Git (PowerShell, inside this folder)**
```
git init
git add .
git commit -m "Financial Building Blocks site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/fbb-presentation.git
git push -u origin main
```

## 4. Turn on GitHub Pages
1. In the repository, open **Settings** → **Pages** (left menu).
2. Under **Build and deployment** → Source: **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)** → **Save**.
4. Wait 1–2 minutes and refresh. The page shows your link: `https://YOUR-USERNAME.github.io/fbb-presentation/`. Open it to check.

## 5. Connect your domain
**Decide the address.** A subdomain is recommended, because it leaves your main domain free for other things. For example:
- `plan.yourdomain.com` (subdomain, recommended)
- `yourdomain.com` (the bare domain)

**In GitHub:** Settings → Pages → **Custom domain** → type the address → **Save**. GitHub adds a `CNAME` file to the repository for you. Don't delete it.

**At your domain registrar** (where you bought the domain), open its DNS settings:

*If you use a subdomain such as `plan.yourdomain.com`*, add one record:

| Type | Name / Host | Value / Points to |
|---|---|---|
| CNAME | `plan` | `YOUR-USERNAME.github.io` |

*If you use the bare domain `yourdomain.com`*, add four records, and remove any old A records for `@`:

| Type | Name / Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `YOUR-USERNAME.github.io` |

## 6. Wait, then switch on HTTPS
- DNS changes take from a few minutes up to 24 hours.
- When Settings → Pages shows "DNS check successful", tick **Enforce HTTPS**. Your site will then open with the padlock at `https://plan.yourdomain.com`.

## 7. Recommended: verify your domain
Your GitHub profile picture → **Settings** → **Pages** → **Add a domain**. Follow the steps: GitHub gives you one TXT record to add at your registrar. This stops anyone else from pointing your domain at their own GitHub site.

## 8. Updating the site later
1. Ask Claude to rebuild `index.html` into this folder after any change.
2. Upload the new `index.html` to the repository (Add file → Upload files → Commit), or with Git:
   ```
   git add .
   git commit -m "Update"
   git push
   ```
3. GitHub redeploys within about a minute. Press Ctrl+F5 to see the change.

---

## Good to know
- **Public repository:** anyone can view the page source, including the product primer summaries. Client figures are not in it: they exist only in the browser during a session and clear on reload.
- **Search engines:** the page asks not to be listed (noindex), so only people with the link should find it.
- **Advisor pages:** Product library and Product matching are reachable by anyone with the link. Share your screen, not the link, when you don't want clients to see them.
- **Branding:** use a domain name and practice name that don't suggest an official Pru Life UK website. The site uses the brand colours only, with no logo.
- **Several advisors, one site:** each advisor opens the site's home screen (the presentation picker), fills in **Your advisor details** at the top and types their name, practice or agency name and mobile number once. These are saved in that advisor's own browser on that device only, so other advisors never see them. They appear in the header, the client PDF and the email draft. **Clear** removes them. Client figures are never saved.
