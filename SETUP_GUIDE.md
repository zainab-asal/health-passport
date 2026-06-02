# GitHub Setup — Step by Step

## 1. Create the repository on GitHub
1. Go to https://github.com/new
2. Repository name: `health-passport`
3. Description: `Privacy-first, offline health record management — GDPR compliant, AES-256-GCM encrypted`
4. Set to **Public** (required for portfolio visibility)
5. Do NOT initialize with README (we have our own)
6. Click **Create repository**

## 2. Copy portfolio files into your project
From your terminal, copy the files generated in this session into your project:

```bash
cd ~/Documents/health-passport-project

# Copy all portfolio files (adjust source path to wherever you saved them)
cp /path/to/README.md .
cp /path/to/LICENSE .
mkdir -p docs .github/workflows .github/ISSUE_TEMPLATE
cp /path/to/docs/SECURITY.md docs/
cp /path/to/.github/workflows/validate.yml .github/workflows/
cp /path/to/.github/ISSUE_TEMPLATE/bug_report.md .github/ISSUE_TEMPLATE/
cp /path/to/.github/ISSUE_TEMPLATE/feature_request.md .github/ISSUE_TEMPLATE/
```

## 3. Initialize git and push

```bash
cd ~/Documents/health-passport-project

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "feat: initial release — GDPR-compliant health passport MVP

- AES-256-GCM encryption with PBKDF2-SHA256 (200,000 iterations)
- Granular consent management (GDPR Art. 6 & 9)
- Full audit logging
- Data portability and right to erasure
- WCAG 2.1 AA accessibility
- Passphrase strength checker"

# Connect to GitHub (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/health-passport.git
git branch -M main
git push -u origin main
```

## 4. Set up GitHub Profile README
1. Create a new repository named exactly: `YOUR_USERNAME` (same as your GitHub username)
2. Initialize with a README
3. Paste the contents of `GITHUB_PROFILE_README.md` into it
4. Commit — it will appear on your GitHub profile page

## 5. Final touches on GitHub
After pushing:
- Go to your repo → Settings → add Topics: `health`, `privacy`, `gdpr`, `encryption`, `web-crypto`, `health-tech`, `javascript`
- Add the website URL if you deploy it later
- Pin the repository on your profile

## 6. Verify CI is running
- Go to your repo → Actions tab
- The `Validate & Lint` workflow should trigger automatically on push
- Green checkmarks = professional signal ✅
