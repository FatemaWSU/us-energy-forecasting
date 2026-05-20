# GitHub Push Instructions

Step-by-step guide to publish this repository to your GitHub account at  
**https://github.com/FatemaWSU**

---

## Prerequisites

- [Git](https://git-scm.com/downloads) installed on your machine
- A [GitHub account](https://github.com/FatemaWSU) (you already have one)
- The downloaded and unzipped project folder

---

## Step 1 — Create the Repository on GitHub

1. Go to **https://github.com/new**
2. Fill in the form:
   - **Repository name:** `us-energy-forecasting`
   - **Description:** `SARIMA & ARIMAX forecasting of U.S. total primary energy consumption (1973–2025) — R, fable, Quarto`
   - **Visibility:** ✅ Public (so recruiters can see it)
   - ❌ Do NOT check "Add a README file" (we already have one)
   - ❌ Do NOT add .gitignore or license (we already have them)
3. Click **Create repository**
4. Copy the HTTPS URL shown — it will be:  
   `https://github.com/FatemaWSU/us-energy-forecasting.git`

---

## Step 2 — Open Terminal / Command Prompt

- **Windows:** Open **Git Bash** (installed with Git) or **PowerShell**
- **Mac / Linux:** Open **Terminal**

---

## Step 3 — Navigate to the Project Folder

```bash
# Replace the path with wherever you unzipped the download
cd path/to/us-energy-forecasting

# Example on Windows:
cd C:\Users\YourName\Downloads\us-energy-forecasting

# Example on Mac:
cd ~/Downloads/us-energy-forecasting
```

Confirm you're in the right place:
```bash
ls        # Mac/Linux
dir       # Windows
# You should see: README.md, data/, notebooks/, reports/, etc.
```

---

## Step 4 — Initialize Git and Make First Commit

```bash
# Initialize a new git repository
git init

# Stage all files
git add .

# Create the first commit
git commit -m "Initial commit: SARIMA/ARIMAX energy forecasting project"
```

---

## Step 5 — Connect to GitHub and Push

```bash
# Add your GitHub repository as the remote origin
git remote add origin https://github.com/FatemaWSU/us-energy-forecasting.git

# Rename the default branch to 'main' (GitHub standard)
git branch -M main

# Push to GitHub
git push -u origin main
```

You will be prompted to sign in to GitHub — use your username and a  
**Personal Access Token** (not your password).

---

## Step 6 — Create a Personal Access Token (if needed)

GitHub no longer accepts passwords for `git push`. Create a token:

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**
   - Direct link: https://github.com/settings/tokens
2. Click **Generate new token (classic)**
3. Set:
   - **Note:** `git push token`
   - **Expiration:** 90 days (or No expiration)
   - **Scopes:** ✅ `repo` (full control of private repositories)
4. Click **Generate token**
5. **Copy the token immediately** — you won't see it again
6. Paste it as your password when Git prompts for it

---

## Step 7 — Verify on GitHub

Visit: **https://github.com/FatemaWSU/us-energy-forecasting**

You should see all files and the formatted README displayed.

---

## Step 8 — Add a Repository Topic Tags (Recommended for Discoverability)

On your repo page:
1. Click the ⚙️ gear icon next to **About** (top right of repo)
2. Add **Topics:** `r`, `time-series`, `arima`, `sarima`, `forecasting`, `energy`, `quarto`, `eia`, `econometrics`, `portfolio`
3. Click **Save changes**

---

## Future Updates

Whenever you make changes locally:

```bash
# Check what changed
git status

# Stage changes
git add .

# Commit with a descriptive message
git commit -m "Add figures from Image folder"

# Push to GitHub
git push
```

---

## Pro Tips for Portfolio

- **Pin this repo** on your GitHub profile: go to your profile → Edit pinned repositories
- **Add a LinkedIn post** linking to the repo when applying for BI/Data Analyst roles
- The `reports/Fatema_FinalReport.pdf` will preview directly in GitHub — great for recruiters
