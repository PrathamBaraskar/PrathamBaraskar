# GitHub Profile README - Setup Instructions (Premium Version)

## 📋 Quick Setup

1. **Create the special repository:**
   - Go to GitHub → Click "+" → "New Repository"
   - **Repository name:** `PrathamBaraskar` (must match your username exactly)
   - Set to **Public**
   - Check "Add a README file"
   - Click "Create repository"

2. **Copy the content:**
   - Copy everything from `README.md` into your new repository's README.md
   - Copy the `assets/logos/` folder to your repo root
   - Copy `.github/workflows/snake.yml` to your repo
   - Commit all changes

3. **Enable the Snake Animation:**
   - Go to your repository → **Actions** tab
   - If prompted, click "I understand my workflows, go ahead and enable them"
   - Find "Generate Contribution Snake Animation" workflow
   - Click "Run workflow" → "Run workflow" button
   - Wait ~1-2 minutes for completion

4. **Verify the output branch:**
   - Go to your repo → **Code** tab → Branch dropdown
   - Select `output` branch
   - Verify these files exist:
     - `github-contribution-grid-snake.svg`
     - `github-contribution-grid-snake-dark.svg`

---

## 🎨 Customization Options

### Change Theme Colors
Edit the stats cards in README.md:
```markdown
# Current: theme=tokyonight
# Options: dark, radical, merko, tokyonight, dracula, github_dark, etc.
theme=tokyonight
```

### Update Social Links
Replace the badge URLs in the header section with your actual links.

### Add/Remove Skills
Modify the tech stack section by adding/removing devicon images:
```html
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/[icon-name]/[icon-name]-original.svg" width="45" height="45"/>
```
Find icon names at: https://devicon.dev/

### WakaTime Integration (Optional)
To enable WakaTime stats:
1. Go to https://wakatime.com/settings/api-key
2. Copy your API key
3. In your repo: Settings → Secrets and variables → Actions → New repository secret
   - Name: `WAKATIME_API_KEY`
   - Value: your API key
4. Uncomment the WakaTime line in README.md

---

## 📁 Files in this folder

| File | Purpose |
|------|---------|
| `README.md` | **Main profile README** - Copy this to your `PrathamBaraskar` repo |
| `README_simple.md` | This instruction file |
| `assets/logos/` | **Your 4 custom logos** (ChromaDB, FAISS, LangGraph, LangChain) |
| `.github/workflows/snake.yml` | GitHub Action for snake animation (daily + manual) |

---

## 🔗 Resources Used

- **Capsule Render:** https://github.com/kyeotic/capsule-render
- **GitHub Readme Stats:** https://github.com/anuraghazra/github-readme-stats
- **DevIcons:** https://devicon.dev/
- **Shields.io:** https://shields.io/
- **Snake Animation:** https://github.com/Platane/snk
- **Typing SVG:** https://github.com/DenverCoder1/readme-typing-svg
- **GitHub Pages Deploy:** https://github.com/crazy-max/ghaction-github-pages
- **Design Guide:** https://medium.com/design-bootcamp/how-to-design-an-attractive-github-profile-readme-3618d6c53783

---

## ⚙️ Manual Steps Required After Push

### 1. Enable GitHub Actions
If this is a new repo, GitHub Actions may be disabled by default:
- Go to **Settings** → **Actions** → **General**
- Select "Allow all actions and reusable workflows"
- Save

### 2. Enable Write Permissions for Workflows
- Go to **Settings** → **Actions** → **General** → **Workflow permissions**
- Select "Read and write permissions"
- Check "Allow GitHub Actions to create and approve pull requests"
- Save

### 3. Verify Snake Animation Works
After first workflow run:
- Check `https://github.com/PrathamBaraskar/PrathamBaraskar/blob/output/github-contribution-grid-snake.svg`
- The animation should play automatically
- Dark version: `github-contribution-grid-snake-dark.svg`

---

## ✅ Verification Checklist

After setup, verify:
- [ ] Repo is public and named `PrathamBaraskar`
- [ ] README.md renders correctly on profile page
- [ ] All 4 custom logos display at same size as other tech logos (45x45)
- [ ] GitHub Stats card shows data
- [ ] Top Languages card shows data
- [ ] GitHub Streak card shows data
- [ ] Snake animation plays (both light/dark themes)
- [ ] Profile Views counter increments
- [ ] Project links work
- [ ] Social links work
- [ ] No broken images or placeholders