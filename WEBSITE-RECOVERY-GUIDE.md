# Meaningful Ideas Website — Recovery and Reconnection Guide

**Purpose:** Use this document if VS Code, the AI coding assistant, Git, or the connection to GitHub/Vercel is lost. It can also be pasted into a new AI coding installation.

**Last updated:** September 26, 2026

## Ready-to-paste instructions for a new AI installation

```text
You are helping maintain the Meaningful Ideas static website.

Repository: https://github.com/MeaningfulIdeas/meaningfulideas.git
GitHub owner: MeaningfulIdeas
Main branch: main
Live website: https://www.meaningfulideas.com
Deployment provider: Vercel, connected to the GitHub repository

This is a static HTML/CSS/JavaScript website. Do not migrate it to a framework unless explicitly requested. The shared stylesheet is css/styles.css. Redirects are in vercel.json. Browser tests are in tests/site.spec.js. GitHub Actions QA is in .github/workflows/qa.yml.

Working preferences:
- Keep explanations simple first. Give the short answer before technical detail.
- Website tasks normally mean: edit files, validate them, run available tests, commit, push to GitHub, and verify the live Vercel result.
- Never claim a website task is complete until the GitHub push succeeds and live verification has been attempted.
- If the user says “don’t do it” or asks only to explore/explain, do not edit, commit, or deploy.
- Preserve existing wording, branding, links, and layout unless the user asks for changes.
- Use absolute file paths when reporting files.
- Never expose, copy, or commit passwords, API keys, cookies, access tokens, or other secrets.

Before editing: check git status, branch, remote, recent commits, and relevant files.
After editing: validate files, run npm test if available, review git diff and git diff --check, commit, push to origin main, and verify the live URL when possible.
```

## Current repository and deployment facts

- GitHub repository: `https://github.com/MeaningfulIdeas/meaningfulideas.git`
- GitHub owner: `MeaningfulIdeas`
- Branch: `main`
- Live website: `https://www.meaningfulideas.com`
- Hosting/deployment: Vercel connected to GitHub
- Site type: static HTML/CSS/JavaScript
- Test command: `npm test`
- Node version used in CI: 20
- Test framework: Playwright
- Current known commit when this guide was created: `ef305cf Add course access redirects`

The Vercel project name, Vercel team name, and DNS registrar are not stored in this repository. Confirm those in the Vercel and domain-provider dashboards if needed.

## If the project folder still exists

Open PowerShell in:

```text
C:\Users\vivek\Documents\Meaningful Ideas\Website\Meaningful ideas vscode
```

Check the connection:

```powershell
git status
git remote -v
git branch -vv
git fetch origin
git status
```

The expected remote is:

```text
origin  https://github.com/MeaningfulIdeas/meaningfulideas.git
```

If the remote is missing or incorrect:

```powershell
git remote remove origin
git remote add origin https://github.com/MeaningfulIdeas/meaningfulideas.git
git branch -M main
git fetch origin
git branch --set-upstream-to=origin/main main
```

Do not use `git push --force` unless the repository owner explicitly approves it.

## If the computer or project folder is new

Install **Visual Studio Code**, **Git for Windows**, and **Node.js LTS** from their official websites:

- https://code.visualstudio.com/
- https://git-scm.com/download/win
- https://nodejs.org/

Then open a new PowerShell window and check:

```powershell
git --version
node --version
npm --version
```

Clone the website:

```powershell
cd "C:\Users\vivek\Documents\Meaningful Ideas\Website"
git clone https://github.com/MeaningfulIdeas/meaningfulideas.git "meaningful ideas vscode"
cd ".\meaningful ideas vscode"
npm ci
npx playwright install chromium
code .
```

If `code` is not recognized, open VS Code normally and choose **File → Open Folder**.

On the first pull or push, Git may open a browser sign-in flow. Use the GitHub account with write access to the repository. Never paste a password or token into a source file or this guide.

## Vercel reconnection

Vercel normally redeploys automatically whenever a commit reaches the connected `main` branch.

1. Go to https://vercel.com/dashboard and sign in to the Vercel account that owns the project.
2. Open the existing Meaningful Ideas project.
3. In **Settings → Git**, confirm the repository is `MeaningfulIdeas/meaningfulideas` and the production branch is `main`.
4. In **Deployments**, confirm a deployment exists for the latest GitHub commit.
5. In **Domains**, confirm `www.meaningfulideas.com` is attached.

If the project is missing, import the existing GitHub repository rather than creating a second site. This is a static site, so normal settings are: framework preset **Other** or none, empty build command, repository root as output directory, no install command, and production branch `main`.

Do not change DNS records unless Vercel specifically says the domain is not connected. DNS is managed at the domain registrar, not GitHub.

## Normal website change workflow

From the project folder:

```powershell
git pull --ff-only origin main
git status
```

After making a change:

```powershell
npm test
git diff --check
git diff
```

Commit and deploy:

```powershell
git add .
git commit -m "Describe the website change"
git push origin main
```

Then check the Vercel deployment and test the live page. A local edit is not deployed until it has been committed and pushed.

If `npm` is unavailable, install Node.js LTS and restart PowerShell/VS Code. If Playwright browsers are missing, run `npx playwright install chromium`.

## Project conventions and preferences

- Use the shared stylesheet at `css/styles.css`.
- New pages should follow the existing header, navigation, footer, typography, and responsive patterns.
- The typography contract in `README.md` is important, especially the intentionally large mobile text.
- Preserve UTF-8 branding characters such as the leaf and sprout emojis.
- Keep external course links pointed to approved Zenler destinations unless specifically asked to change them.
- Use `vercel.json` for simple Vercel redirects.
- Some old membership routes use individual redirect pages under `courses/meaningful-ideas-membership/contents/` because dynamic Vercel rules did not reliably match those paths.
- Do not put protected course content, credentials, or private video URLs into the repository.
- Images and ordinary graphics can be stored in `assets/` and deployed through GitHub/Vercel. Large videos should normally remain on a video host such as YouTube or another dedicated provider.

## Current important redirects

The current `vercel.json` includes these source routes:

```text
/courses/meaningful-ideas-membership
/courses/meaningful-ideas-membership/contents/
/fp/guiding-without-controlling-free-course
/courses/maximum-change/buy
/courses/maximum-change
/fp/guiding-without-controlling-free-course/u7OMi01
/fp/guiding-without-controlling-free-course/u7OMi01-copy
/support
/investment
```

Main Zenler destinations:

```text
https://meaningfulideas.newzenler.com/fp/guiding-without-controlling-free-course
https://meaningfulideas.newzenler.com/courses/maximum-change/
https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership
https://meaningfulideas.newzenler.com/support
https://meaningfulideas.newzenler.com/login
```

## Troubleshooting

### The live site shows an old version

Check that the commit was pushed and that Vercel deployed it:

```powershell
git status
git log -1 --oneline
git branch -vv
```

### A route returns Vercel 404

Check that the route is in `vercel.json` or has a matching `index.html` route directory; the change was pushed to `main`; Vercel deployed that commit; and the source path matches exactly, including capitalization and trailing-slash behavior.

### Git authentication fails

Sign in through GitHub Desktop, Git Credential Manager, or the browser flow offered by Git. Never put a personal access token in `vercel.json`, HTML, JavaScript, or this guide.

### Vercel cannot find the repository

The Vercel account must be authorized to access the MeaningfulIdeas GitHub organization/repository. Reconnect the GitHub integration in Vercel, then import the existing repository.

## Backup recommendations

Keep a copy of this file outside the computer, such as in a cloud drive or a password-manager secure note. The GitHub repository backs up the website files, but not account passwords, Vercel ownership, domain registrar access, or private credentials.

Separately maintain access to the recovery methods for the GitHub account, Vercel account, and domain registrar. Never write passwords or authentication tokens into this document.
