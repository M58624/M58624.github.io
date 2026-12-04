# Antigravity CLI Jet — Personal GitHub Pages Site

Minimalist static GitHub Pages site (`https://<username>.github.io/`) providing the application homepage, privacy policy, and terms of service for the personal **Antigravity CLI Jet** (`antigravity-cli-jet`) Google OAuth project.

## Files

- `index.html` — Application homepage describing the personal automation tool and linking to legal pages.
- `privacy.html` — Privacy Policy stating personal-only use and zero third-party collection/sharing.
- `terms.html` — Minimalist Terms of Service.
- `.nojekyll` — Serves static HTML directly on GitHub Pages without Jekyll processing.

## Publishing on GitHub Pages

1. Create a **public** repository on GitHub named **`<your-github-username>.github.io`** (must match your GitHub username exactly, lowercase).
2. Push this directory to `main`:
   ```bash
   cd ~/projects/workspace/github-pages
   git init -b main
   git add .
   git commit -m "feat: add minimalist GitHub Pages site for Antigravity CLI Jet"
   git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → **Save**
4. Wait ~1–2 minutes and verify:
   - `https://<your-github-username>.github.io/`
   - `https://<your-github-username>.github.io/privacy.html`
   - `https://<your-github-username>.github.io/terms.html`

## Switching `antigravity-cli-jet` to Published (In Production)

1. Open Google Cloud Console → select **`antigravity-cli-jet`** → **Google Auth Platform → Branding**:
   - **App name:** `Antigravity CLI Jet`
   - **Application home page:** `https://<your-github-username>.github.io/`
   - **Application privacy policy link:** `https://<your-github-username>.github.io/privacy.html`
   - **Application terms of service link:** `https://<your-github-username>.github.io/terms.html`
   - **Authorized domains:** `<your-github-username>.github.io`
   - Click **Save**.
2. Go to **Google Auth Platform → Audience** → click **Publish App** → confirm.
   - Because this is strictly for personal use, you do **not** need to submit for Google's public app verification (the first time you re-authorize, click **Advanced → Go to Antigravity CLI Jet (unsafe)** once; refresh tokens will no longer expire every 7 days).
