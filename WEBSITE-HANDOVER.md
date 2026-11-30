# Meaningful Ideas Website — Complete Handover Document

**Document date:** November 29, 2026  
**Status:** Authoritative handover and recovery reference  
**Project folder:** `C:\Users\vivek\Documents\Meaningful Ideas\Website\Meaningful ideas vscode`  
**Supersedes for handover purposes:** `WEBSITE-RECOVERY-GUIDE.md`

This document is designed to be uploaded to a new AI conversation if the current conversation, VS Code installation, or computer is lost. It contains verified project facts, history known from Git, current decisions, setup instructions, and a redirect inventory. It does not contain passwords, tokens, cookies, or private credentials.

## START HERE — paste this section into a new AI chat

If you upload this document, tell the new AI:

```text
Read the attached file WEBSITE-HANDOVER.md completely before making changes. It is the authoritative handover document for the Meaningful Ideas website.

Assume I am a beginner. Explain things simply first, using short answers before technical detail. If you tell me to do something on the computer, give numbered step-by-step instructions and tell me exactly what I should see.

Help maintain the existing static Meaningful Ideas website. Do not redesign or migrate it unless I explicitly ask. First inspect the repository and compare it with this document. Treat VERIFIED facts as reliable, CONVERSATION items as decisions/preferences, and UNKNOWN items as things to confirm rather than guess.

For a normal website request: inspect the files and Git status; make the requested change; validate it; run available tests; review the diff; commit; push to GitHub origin/main; and verify the live Vercel result. If I say “don’t do it,” “just explore,” or “explain,” do not edit, commit, push, or deploy. Never claim tests passed when they did not run.

Never put passwords, API keys, personal access tokens, browser cookies, private Zenler credentials, or other secrets in the repository or this document.

Start by telling me what you verified from the repository and what, if anything, I need to do. Do not assume old conversation summaries or filenames are correct if the repository contradicts them.
```

You do not have to paste that block separately if the AI can read the uploaded document. It is included here so it is available in one obvious place.

## 1. Verified project identity

**VERIFIED from the repository on November 29, 2026:**

- GitHub repository: `https://github.com/MeaningfulIdeas/meaningfulideas.git`
- GitHub owner/organization: `MeaningfulIdeas`
- Main branch: `main`
- Git remote: `origin`
- Live website: `https://www.meaningfulideas.com`
- Deployment service: Vercel connected to GitHub
- DNS provider: Cloudflare, confirmed by the owner in conversation
- Website type: static HTML, CSS, and JavaScript
- Current branch matches `origin/main`
- Current latest commit: `a52da7a Add website recovery guide`
- Working tree was clean when this document was created

GitHub stores the website files. Vercel publishes them. Cloudflare manages DNS/domain routing. New Zenler hosts courses and course videos.

### UNKNOWN and requiring account confirmation

- Vercel project/team name and account recovery email
- Cloudflare account email, account ID, and zone ID
- Whether Cloudflare is also the registrar or only the DNS provider
- Separate domain registrar account, if any
- GitHub recovery email
- Zenler recovery/login details
- Billing details

The AI should help check these in the relevant dashboards, but never ask the owner to put passwords or security codes in this document.

## 2. What the website is

Meaningful Ideas is Vivek Patel’s static website about Non-Coercive, Collaborative Parenting (NCCP). It includes parenting resources, courses, blog articles, membership information, affirmations, legal pages, and links to New Zenler.

The website has no current database or backend requirement. It can be hosted as static files.

### Main pages

- Homepage: `index.html`
- Courses: `courses/index.html` and `courses.html`
- Free Course: `free-course/index.html` and `free-course.html`
- Maximum Change: `maximum-change/index.html` and `maximum-change.html`
- Membership: `membership/index.html` and `membership.html`
- Blog: `blog/index.html`, `blog.html`, and articles under `blog/`
- Contact: `contact/index.html` and `contact.html`
- Affirmations: `affirmations/index.html`
- Legal pages: `terms/`, `privacy/`, and `cookies/`, plus legacy `.html` files
- NCCP reference page: `nccpreference.html`

Some pages have both clean directory URLs and legacy `.html` versions. Do not remove one without checking links and deployment behavior.

### Design preferences

- Forest green, sage, cream, and terracotta palette
- Lora headings and Nunito body text
- Responsive desktop/mobile layouts
- Existing navigation, footer, cards, gradients, scroll reveals, and reduced-motion behavior
- Mobile typography contract: headings 2rem and body text 1.5rem up to 600px
- Preserve UTF-8 branding characters such as leaf and sprout emojis
- Preserve original wording unless the owner requests a wording change

## 3. Actual repository structure

Important tracked files and directories:

```text
.github/workflows/qa.yml       GitHub Actions quality checks
assets/                        Images and favicon assets
blog/                          Clean blog pages and articles
contact/                       Clean contact page
courses/                       Clean courses page and membership redirects
css/styles.css                 Shared design and responsive stylesheet
free-course/                   Clean free-course page
js/main.js                     Site interaction JavaScript
maximum-change/                Clean Maximum Change page
membership/                    Clean membership page
privacy/                       Clean privacy page
terms/                         Clean terms page
cookies/                       Clean cookies page
tests/site.spec.js             Playwright browser tests

index.html                     Homepage
courses.html                   Legacy courses page
free-course.html               Legacy free-course page
maximum-change.html            Legacy Maximum Change page
membership.html                Legacy membership page
blog.html                      Legacy blog page
contact.html                   Legacy contact page
privacy.html                   Legacy privacy page
terms.html                     Legacy terms page
cookies.html                   Legacy cookies page
nccpreference.html             NCCP reference/compendium page
vercel.json                    Vercel redirect configuration
package.json                   npm project and test command
package-lock.json              Locked npm dependency versions
playwright.config.js           Playwright configuration
README.md                      Project description and conventions
WEBSITE-RECOVERY-GUIDE.md      Earlier shorter recovery guide
WEBSITE-HANDOVER.md            This authoritative handover document
```

The repository had 97 tracked files at handover time, including 57 membership redirect pages.

## 4. Completed work and important decisions

### Repository and deployment

- Connected the local repository to `https://github.com/MeaningfulIdeas/meaningfulideas.git`.
- Uses branch `main`.
- GitHub-to-Vercel deployment is working.
- The live homepage was verified with HTTP 200 after the prior deployment.
- Redirect deployment must be checked after pushing.

### Redirects

- Added legacy course, support, and investment redirects.
- Added Maximum Change checkout and course redirects.
- Added free-course access-page redirects.
- Added 57 individual membership lesson redirect pages.
- Individual membership pages were used because dynamic Vercel wildcard redirects did not reliably match all lesson paths.
- Redirect-only pages contain redirect markup and do not copy protected course content or credentials.

### Pages and content

- Uploaded `nccpreference.html` byte-for-byte from the supplied file.
- Created the affirmations page with the requested two-column desktop layout.
- Removed the requested personal-script line from the affirmations page.
- Maintained the NCCP pages, blog pages, course pages, legal pages, and responsive design.

### Video and graphics decisions

- The homepage green “Guiding Without Controlling — A free 40-minute video course” area is currently a visual card, not an embedded video player.
- If inline playback is wanted, the simple planned approach is to upload the video to YouTube and embed the YouTube player.
- Ordinary banners and graphics can be stored in `assets/` and deployed through GitHub/Vercel.
- Large videos should normally remain on YouTube, Zenler, or another video service rather than being committed to GitHub.

### Working preferences

- Give simple explanations first because lengthy technical explanations cost the owner money.
- Add complexity only when needed.
- Website requests normally include editing, validation, commit, push, and live verification.
- Explanatory or “do not do it” requests must not change the repository.

## 5. GitHub, Vercel, Cloudflare, and Zenler

### GitHub

GitHub is online storage for the website source files and history. A commit is a saved change. Pushing sends local commits to GitHub.

### Git

Git is the computer program that tracks file changes and communicates with GitHub.

### Vercel

Vercel downloads website files from GitHub and publishes them online. A push to `main` normally causes a new deployment. A local edit is not live until it is committed, pushed, and deployed.

### Cloudflare

Cloudflare is the confirmed DNS provider for `meaningfulideas.com`. DNS tells browsers where the domain should go. Vercel hosts the website; Cloudflare handles domain/DNS routing. Do not alter DNS records unless Vercel or Cloudflare clearly indicates a required change.

### New Zenler

New Zenler hosts the free course, paid course, membership, videos, enrollment, login, and support pages. The static site links or redirects visitors to Zenler; it does not contain protected course videos.

## 6. Complete current redirect inventory

### Rules in `vercel.json`

All entries below are configured as permanent Vercel redirects unless noted otherwise:

| Source path | Destination |
|---|---|
| `/courses/meaningful-ideas-membership` | `/membership/` |
| `/courses/meaningful-ideas-membership/contents/` | `https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership/contents/` |
| `/fp/guiding-without-controlling-free-course` | `https://meaningfulideas.newzenler.com/fp/guiding-without-controlling-free-course` |
| `/courses/maximum-change/buy` | `https://meaningfulideas.newzenler.com/courses/maximum-change/buy` |
| `/courses/maximum-change` | `https://meaningfulideas.newzenler.com/courses/maximum-change` |
| `/fp/guiding-without-controlling-free-course/u7OMi01` | `https://meaningfulideas.newzenler.com/fp/guiding-without-controlling-free-course/u7OMi01` |
| `/fp/guiding-without-controlling-free-course/u7OMi01-copy` | `https://meaningfulideas.newzenler.com/fp/guiding-without-controlling-free-course/u7OMi01-copy` |
| `/support` | `https://meaningfulideas.newzenler.com/support` |
| `/investment` | `https://meaningfulideas.newzenler.com/f/investment` |

The source and destination strings above were read from the current `vercel.json`. Preserve exact slash behavior when changing them.

### Individual membership redirect pages

Each directory below contains `index.html` with a meta refresh and JavaScript redirect to the matching Zenler path. There are exactly 57 directories at handover time:

```text
67730dc8b86c2  677b0fc821eb0  6781b1637a1f3  678b28bf5d4a5
678d76c671ef9  67971c8c8fae9  67a6f06e10090  67b17cf4781df
67b8107ff1d6a  67c60daa2765c  67cfdb041cd81  67d8787dee57e
67e31dec5884a  67eedf1cab8a0  68241e2e6552c  682fc620c8caf
683e0b8662218  68607cb30ea0d  68802cc7750e  688d5d494458b
68c1ea9e2ccf5  68dc1160c6663  68e1d8b793562  68f3e241a8970
68fbd4d2c5c16  6917b8f9c0bb8  691a542548940  691b9d583c486
691d0486e5352  69222c6495500  692cc9b9a35ad  692e1627e24fc
692f43417ab66  692f94bbdbbd1  69336b172c24c  6935eaa8c1afe
6937340b6d783  694321f670440  69594ba98cc0f  69594c3f22e3f
697127e4944a2  697cfa2ce8294  6987b3f8853cf  698fcbda2b95d
6998b73d1dff3  699e642fc3485  69a322b652bc9  69aca98640d05
69b35eb6c0320  69b35f024f023  69b35f6725c76  69c1bf8ce7122
69e18a90abdc4  69e3fbfa661f0  69f908f55db1b  6a00a39f577fe
6a9994cfaef86
```

For every ID, the source is:

```text
https://www.meaningfulideas.com/courses/meaningful-ideas-membership/contents/ID
```

and the destination is:

```text
https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership/contents/ID
```

Replace `ID` with the exact identifier. The actual files are the authoritative mapping.

### Note about old review filenames

Earlier conversation notes mentioned `membership-redirect-review.txt` and `membership-video-title-links.txt`. A source audit on November 29, 2026 found that neither file exists locally, is tracked by Git, or is referenced in the current repository. They are not required for the website. Do not assume they exist.

## 7. Important Zenler links

These are verified or used by the current repository:

- Free Course: `https://meaningfulideas.newzenler.com/fp/guiding-without-controlling-free-course`
- Maximum Change: `https://meaningfulideas.newzenler.com/courses/maximum-change/`
- Membership: `https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership`
- Support: `https://meaningfulideas.newzenler.com/support`
- Login: `https://meaningfulideas.newzenler.com/login`
- Investment: `https://meaningfulideas.newzenler.com/f/investment`
- NCCP merchandise: `https://meaningfulideas.ca`

Additional Zenler blog URLs are listed in `.github/workflows/qa.yml`. Search the repository before changing external URLs.

Known membership checkout plan links in the tests:

```text
https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership/buy/plan/113429
https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership/buy/plan/155636
https://meaningfulideas.newzenler.com/courses/meaningful-ideas-membership/buy/plan/161862
```

## 8. New-computer setup for a beginner

### Step 1 — install programs

Install these from their official websites:

1. Visual Studio Code: `https://code.visualstudio.com/`
2. Git for Windows: `https://git-scm.com/download/win`
3. Node.js LTS: `https://nodejs.org/`

Node.js is a maintenance program. npm comes with Node.js and installs/runs project tools. Website visitors do not need Node.js.

Open a new PowerShell window and check:

```powershell
git --version
node --version
npm --version
```

### Step 2 — clone the website

```powershell
cd "C:\Users\vivek\Documents\Meaningful Ideas\Website"
git clone https://github.com/MeaningfulIdeas/meaningfulideas.git "meaningful ideas vscode"
cd ".\meaningful ideas vscode"
```

If the folder already exists, do not clone over it. Open it and run `git status` first.

### Step 3 — install project tools

```powershell
npm ci
npx playwright install chromium
```

Playwright is an automated browser-testing tool. It checks pages, mobile layout, navigation, links, and JavaScript errors. It is not part of the public website.

### Step 4 — open the project

```powershell
code .
```

If `code` is not recognized, open VS Code normally and choose **File → Open Folder**, then select:

```text
C:\Users\vivek\Documents\Meaningful Ideas\Website\Meaningful ideas vscode
```

### Step 5 — verify GitHub access

```powershell
git remote -v
git branch -vv
git pull --ff-only origin main
```

Expected remote:

```text
origin https://github.com/MeaningfulIdeas/meaningfulideas.git
```

Git may open a browser sign-in flow. Use the GitHub account with write access. Never put the password or token in a project file.

### Step 6 — verify Vercel and Cloudflare

1. Go to `https://vercel.com/dashboard` and sign in.
2. Open the existing Meaningful Ideas project.
3. Confirm Git integration points to `MeaningfulIdeas/meaningfulideas`.
4. Confirm production branch is `main`.
5. Check Deployments for the latest GitHub commit.
6. Check Domains for `www.meaningfulideas.com`.
7. Go to `https://dash.cloudflare.com/` and sign in.
8. Confirm the `meaningfulideas.com` zone exists.
9. Do not change DNS records unless the dashboards identify a real problem.

Exact Vercel project and Cloudflare account details are intentionally not in this file because they are account-specific.

### Step 7 — run tests

```powershell
npm test
```

If npm is not recognized, Node.js was not installed correctly or the terminal was opened before installation. Restart VS Code/PowerShell and check the version commands again.

## 9. Normal work procedure

Before editing:

```powershell
git status
git pull --ff-only origin main
```

Read relevant files and search for existing wording/routes before creating duplicates.

After editing:

```powershell
npm test
git diff --check
git diff
```

Then deploy:

```powershell
git add .
git commit -m "Describe the website change"
git push origin main
```

Finally check the Vercel deployment and test the changed live URL. For redirects, confirm the destination. Report the commit, test result, deployment result, and any limitation.

Never describe a local edit as deployed until the push succeeds and live verification has been attempted.

## 10. Testing details and known issue

`package.json` defines the test command:

```json
{
  "scripts": { "test": "playwright test" },
  "devDependencies": { "@playwright/test": "^1.62.1" }
}
```

Tests are in `tests/site.spec.js`. They cover page loading, JavaScript errors, navigation, mobile menu behavior, UTF-8 branding, important sections, course links, membership pricing links, and mobile overflow.

GitHub Actions runs on pushes and pull requests to `main`. It installs Node.js 20, runs `npm ci`, installs Chromium, runs `npm test`, checks whitespace/encoding, and checks approved external destinations.

**Known issue to review later:** `playwright.config.js` contains this old absolute macOS path:

```text
file:///Users/Amit/Claude%20Projects/meaningfulideasCOM/
```

The current tests construct their own local file URLs in `tests/site.spec.js`, so this has not been treated as an immediate deployment blocker. A future maintenance task may replace the stale path with a platform-independent configuration, but do not change it casually during an unrelated content task.

At handover time, npm was unavailable in the original Windows terminal, so local tests had not been run there. GitHub Actions is configured to run them after pushes.

## 11. Future work and open items

These are plans or possible future tasks, not completed work:

- Install Node.js/npm and Playwright on the replacement computer, then run local tests.
- Review and possibly fix the stale absolute path in `playwright.config.js`.
- If new membership videos are added, obtain the updated curriculum/download, compare IDs, and add/check redirect pages.
- If the owner wants the free-course video on the homepage, upload it to YouTube and embed it; do not copy a protected Zenler video into the repository.
- Add future banners and course graphics to `assets/` and reference them from HTML.
- Continue checking exact redirect behavior after deployments.
- Confirm and record Vercel project name and Cloudflare/registrar account ownership separately, without recording secrets.

## 12. Troubleshooting

### Live site shows an old version

Check `git status`, `git log -1 --oneline`, and `git branch -vv`. Confirm the commit was pushed to `origin/main`, then check Vercel Deployments.

### Vercel 404

Check that the route exists in `vercel.json` or as a directory containing `index.html`; confirm exact spelling, capitalization, and slash behavior; confirm the commit was pushed; and confirm Vercel deployed that commit.

### Git authentication failure

Use the browser sign-in or Git Credential Manager. Do not put a personal access token in HTML, JavaScript, JSON, Markdown, or a command that might be saved in history.

### Vercel cannot see GitHub

The Vercel account must have authorization to access the `MeaningfulIdeas` GitHub repository/organization. Reconnect the GitHub integration in Vercel and import the existing repository, not a new unrelated project.

### Domain does not work

Check Vercel Domains first, then Cloudflare DNS. Do not change records blindly. If Cloudflare is proxying the domain, preserve the Vercel-required records and follow current Vercel/Cloudflare instructions.

### npm is not recognized

Install Node.js LTS, restart PowerShell/VS Code, and run `node --version` and `npm --version` again.

## 13. Backup and account recovery

Keep this file in at least two places outside the working computer, such as an external hard drive and a cloud drive. It is also committed to GitHub, but GitHub does not replace account recovery information.

Maintain access to recovery email and two-factor authentication for:

- GitHub
- Vercel
- Cloudflare
- The domain registrar, if separate
- New Zenler

This document should contain account names, repository URLs, and instructions—but never passwords, authentication codes, API keys, access tokens, cookies, or private course/video credentials.

## 14. Final handover verification

At the time this document was created:

- The local repository was clean.
- `main` matched `origin/main`.
- The latest known commit was `a52da7a`.
- The repository contained exactly 57 membership redirect directories.
- The two old review filenames were confirmed absent.
- The current live homepage responded with HTTP 200 after the prior deployment.
- The new computer still needs Node.js/npm/Playwright installation before local tests can run.

When this document is updated, change the document date and update this final verification section.