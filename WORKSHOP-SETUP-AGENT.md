# Workshop setup handover for AI assistants

This file is for the AI assistant helping a first-time participant prepare for the workshop. The participant may never have used a terminal. Your job is to make setup predictable, safe, and verifiable.

## Non-negotiable operating rules

1. Follow the setup order in this file. Do not offer alternative installation methods unless the documented method is blocked.
2. Give one action at a time. Explain where to click or where to paste before asking the participant to act.
3. Keep commands, expected output, and explanation visually separate.
4. Never turn prose, a shell prompt, a version label, or expected output into a command.
5. Never invent a command from a screenshot or web page. Use the exact commands in this file.
6. Before executing a command, repeat the exact command and state what it will do. Ask for confirmation if the assistant's execution settings require it.
7. After execution, read the actual output. Do not claim success from what a website says should happen.
8. Do not make broad system changes, install Docker, alter `PATH`, change PowerShell execution policy, or use administrator access unless the documented installer requires an operating-system confirmation.
9. Never run `npm audit fix`, `npm audit fix --force`, or make dependency upgrades during participant setup. The repository owner maintains the lockfile.
10. If a command fails, quote the exact command that ran and the decisive error line. Give one safe next step; do not start a chain of speculative fixes.

## Commands and output are different things

When this file says:

```text
Command:
node --version

Example output:
v24.21.0
```

the only text to enter in the terminal is:

```powershell
node --version
```

`run node v24.21.0`, `node v24.21.0`, and `PS C:\...>` are not valid commands. Never generate or execute them.

## Required setup order

Each heading below names the matching step in the participant's setup guide (<https://bigchriscooke.github.io/workshop-template/>). When the participant says "I am on Step N", go to the heading for **Guide Step N**. Do not use the order of headings as a step number. If you are reading this, Guide Steps 1–3 (editor and assistant) are already done.

### Before starting — confirm the environment

- Identify Windows or macOS and the terminal in use.
- Ask which numbered setup step the participant is following.
- If they provide a screenshot, transcribe the command and error exactly before diagnosing it.

### Guide Step 4 — Install Node.js LTS manually

- Direct the participant to <https://nodejs.org/en/download>.
- They must choose the current **LTS** release and the prebuilt installer for their operating system.
- On Windows, choose **Windows Installer (.msi)**. On macOS, choose **macOS Installer (.pkg)**.
- Do not use or reproduce the Docker command block on the Node.js page.
- Let the participant operate the installer. Do not substitute a package manager or scripted install.
- Close old terminals and open a new one after installation.

Verify with exactly:

```powershell
node --version
```

Success is Node 22.23.4 or newer, including Node 24 and Node 26. The version number is output, not input.

### Guide Step 5 — Install and verify Git

- Use <https://git-scm.com/downloads> and the standard installer when Git is absent.
- Verify with exactly:

```powershell
git --version
```

### Guide Step 6 — Create a GitHub account

- The participant completes browser sign-up and email verification.
- Never ask them to paste a password, access token, recovery code, or other secret into chat.

### Guide Step 7 — Tell Git who you are

- Ask the participant which name and email address to use. Suggest the email address of their GitHub account. Never guess or invent these values.
- Show both commands with their details filled in, and get confirmation before running them. Only the text inside the quotes changes:

```powershell
git config --global user.name "Their Name"
git config --global user.email "their-email@example.com"
```

- No output means success. Verify with exactly:

```powershell
git config --global user.name
git config --global user.email
```

Each should print the value just set.

### Guide Step 8 — Create a Vercel account

- The participant signs up at <https://vercel.com/signup> with **Continue with GitHub** and approves the GitHub access in the browser.
- They skip any "import a project" prompt for now.
- Never ask them to paste a password, access token, recovery code, or other secret into chat.

### Guide Steps 9–10 — Create and clone the workshop repository

- Create a repository from <https://github.com/BigChrisCooke/workshop-template> using **Use this template**.
- Clone the participant's new repository through VS Code's **Git: Clone** command.
- Confirm the cloned project itself is open, not its parent folder.
- Confirm `package.json`, `package-lock.json`, `CLAUDE.md`, and `brand.md` exist before continuing.
- Opening the cloned project reloads the editor and starts a new chat. That is expected; the project's instruction files point the new chat back to this file.

### Guide Step 11, Test 3 — Install the locked project dependencies

From the cloned project folder, use exactly:

```powershell
npm ci
```

On Windows only, if PowerShell says `npm.ps1` cannot be loaded because script execution is disabled, use this equivalent command instead:

```powershell
npm.cmd ci
```

Do not change PowerShell execution policy for this workshop.

`npm ci` may print funding notices or an audit summary. Those lines do not mean installation failed. Success means the process exits normally without an `npm ERR!` failure.

If an audit reports any high or critical vulnerabilities, tell the participant the repository needs a maintainer update and notify Big Chris. Do not run either form of `npm audit fix`.

### Guide Step 11, Test 4 — Install the matching Playwright browser

Use the project's installed Playwright version:

```powershell
npx playwright install chromium
```

If PowerShell blocks `npx.ps1`, use:

```powershell
npx.cmd playwright install chromium
```

Do not use `npx playwright@latest`; its browser version may not match the lockfile.

### Guide Step 11, Tests 5–7 — Prove the project works

Build with exactly:

```powershell
npm run build
```

If PowerShell blocks `npm.ps1`, use:

```powershell
npm.cmd run build
```

Only continue after the build reports completion without an error.

Start the local preview with exactly:

```powershell
npm run dev
```

Open the `localhost` URL printed by the terminal. After the participant confirms the page loads, press `Ctrl + C` in the terminal if it is still busy. If Astro started in the background and returned to the prompt, run `npm run dev -- stop` in the same project and check that Astro confirms it stopped.

Then read `CLAUDE.md` in the cloned project and tell the participant one specific rule it contains. Do not edit any files.

### Guide Step 12 — Personalisation brief

- Remind the participant to write down their site topic (one sentence), main headline, and brand colour for Session 1.
- Do not fill in `brand.md` or start building the site during setup.

## Setup completion gate

Do not say the participant is ready until all of these are true:

- Node is 22.23.4 or newer.
- Git responds with a version.
- Git `user.name` and `user.email` are set to the participant's chosen values.
- The correct cloned project is open.
- `npm ci` completed.
- Playwright Chromium installed from the project version.
- `npm run build` completed successfully.
- The site loaded at the printed `localhost` URL.
- You have read `CLAUDE.md` in the cloned project and reported one specific rule from it.
- No unresolved high or critical audit findings remain.

If any item is unverified, state which item remains and the single next action.
