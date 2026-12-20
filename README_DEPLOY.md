# GitHub Pages Deployment Guide (`Sooraj0845/dec31-deck-sprint`)

**Target Live URL:** `https://sooraj0845.github.io/dec31-deck-sprint/`  
**Repository:** `https://github.com/Sooraj0845/dec31-deck-sprint`  
**Required Tooling:** Git 2.47+ and a web browser only (no JavaScript build tools or extra CLI utilities needed).

---

## Step 1: Create the Empty Repository on GitHub Web UI

1. Sign in to GitHub as **`Sooraj0845`**.
2. Open `https://github.com/new`.
3. Set **Repository name** to `dec31-deck-sprint`.
4. Choose **Public** (required for free-tier GitHub Pages).
5. Leave **Add a README file**, **.gitignore**, and **License** **unchecked** so the repo starts empty.
6. Click **Create repository**.

---

## Step 2: Push `portfolio/` Contents Using Git 2.47 (Windows PowerShell)

GitHub Pages serves `index.html` from the repository root on `main`. Copy `portfolio/` into a clean staging folder outside the workspace (or initialize directly inside a publish copy) so `index.html`, `styles.css`, and `samples/` sit at the root of `dec31-deck-sprint`.

Run these exact PowerShell commands:

```powershell
# 1. Verify Git 2.47 is available
git --version

# 2. Create a clean staging folder for the Pages repo and copy portfolio files
$publishDir = "$env:USERPROFILE\dec31-deck-sprint-pages"
New-Item -ItemType Directory -Force -Path $publishDir | Out-Null
Copy-Item -Path "C:\Users\Suraj kumar\.gemini\antigravity\scratch\dec31-revenue-sprint\portfolio\*" -Destination $publishDir -Recurse -Force
Remove-Item -Path "$publishDir\README_DEPLOY.md" -ErrorAction SilentlyContinue

# 3. Initialize Git, commit, and push to Sooraj0845/dec31-deck-sprint
Set-Location $publishDir
git init -b main
git config user.name "Sooraj0845"
git config user.email "s31783203@gmail.com"
git add .
git status
git commit -m "Publish Dec 31 Deck & Carousel Sprint portfolio"
git remote add origin https://github.com/Sooraj0845/dec31-deck-sprint.git
git push -u origin main
```

*(If Git prompts for authentication, complete the browser login / Personal Access Token prompt for `Sooraj0845`.)*

---

## Step 3: Enable GitHub Pages via GitHub Web UI

1. Open `https://github.com/Sooraj0845/dec31-deck-sprint/settings/pages`.
2. Under **Build and deployment -> Source**, select **Deploy from a branch**.
3. Under **Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait 1–2 minutes and refresh the Pages settings screen until the live banner shows:
   `Your site is live at https://sooraj0845.github.io/dec31-deck-sprint/`

---

## Step 4: Verify Relative Assets & Links Live

Open `https://sooraj0845.github.io/dec31-deck-sprint/` in a browser (and mobile view) and confirm:
- `styles.css` loads cleanly (dark slate editorial theme, zero unstyled HTML).
- Both specimen tabs (`Pitch Deck Before / After` and `5-Card Authority Carousel`) render crisp SVGs (`./samples/slide_before_after.svg` and `./samples/carousel_pack_preview.svg`).
- Email CTA opens `mailto:s31783203@gmail.com` and GitHub link points to `https://github.com/Sooraj0845`.

---

## Updating Later After Portfolio Edits

Whenever you update any file in `portfolio/`, re-sync and push from `$publishDir`:

```powershell
$publishDir = "$env:USERPROFILE\dec31-deck-sprint-pages"
Copy-Item -Path "C:\Users\Suraj kumar\.gemini\antigravity\scratch\dec31-revenue-sprint\portfolio\*" -Destination $publishDir -Recurse -Force
Remove-Item -Path "$publishDir\README_DEPLOY.md" -ErrorAction SilentlyContinue
Set-Location $publishDir
git add .
git commit -m "Update portfolio specimens and sprint copy"
git push
```
