# My Portfolio

One-page portfolio built from your resume and GitHub.

## How to add your content

1. Open **`index.html`** in a text editor (or Cursor).
2. Find the **`PORTFOLIO`** object (search for `const PORTFOLIO = {`).
3. Edit the values:
   - **name** – Your full name
   - **tagline** – e.g. "Software Developer | React & Node"
   - **about** – Paste your resume summary (2–3 sentences)
   - **email** – Your email
   - **githubUrl** – Your GitHub profile URL (e.g. `https://github.com/GorleDivya`)
   - **linkedInUrl** – (optional) Your LinkedIn profile
   - **experience** – Jobs from your resume (role, company, period, bullet points)
   - **education** – Degree, school, year
   - **skills** – List of skills
   - **projects** – Project name, description, GitHub/repo URL, tech used
   - **contact** – Short contact line

4. Save the file and open **`index.html`** in your browser (double-click or drag into Chrome/Edge).

## Put portfolio on GitHub and add link to your profile

### 1. Create a repo and push your portfolio

In a terminal (PowerShell), run from your **portfolio** folder:

```powershell
cd "c:\Users\DELL\OneDrive\Desktop\ai app\portfolio"
git init
git add index.html README.md .nojekyll
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/GorleDivya/portfolio.git
git push -u origin main
```

**First time:** Create the repo on GitHub first: go to [github.com/new](https://github.com/new), set name to **portfolio**, leave it empty, then run the commands above. Use your GitHub username/password or a Personal Access Token when `git push` asks for credentials.

### 2. Turn on GitHub Pages

- On GitHub, open your **portfolio** repo.
- Go to **Settings** → **Pages**.
- Under **Source**, choose **Deploy from a branch**.
- Branch: **main**, folder: **/ (root)** → **Save**.
- After a minute or two, your portfolio will be at:  
  **https:file:///C:/Users/divya/Downloads/index.html#contact**

### 3. Add portfolio link to your GitHub profile

- On GitHub, click your **profile picture** (top right) → **Your profile**.
- Click **Edit profile**.
- In **Website**, paste: `https://gorledivya.github.io/portfolio/`
- Click **Save**.

Your portfolio link will then show on your GitHub profile.
