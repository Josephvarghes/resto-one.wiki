# Welcome to the RestoOne Wiki

RestoOne is a multi-role, real-time restaurant ordering platform (FastAPI backend, React frontend). This page explains how to work on the project and the company rules for using AI tools. **Read it fully before your first task.**

Other pages: [Claude Usage Audit](Claude-Usage-Audit) · [Project Progress](Project-Progress) · [Meeting Decision](Meeting-Decision)

---

## 1. Getting started as a new employee

1. **Complete AI training first.** You get access to AI tools (Claude, Antigravity) only after a senior confirms you have finished the AI-usage training.
2. **Read the project context:**
   - `README.md`: what the app does and how to run it.
   - `CLAUDE.md`: architecture, domain rules, conventions and known gaps. Claude Code reads this file automatically.
3. **Run the project locally** by following the Quick Start in `README.md`: backend on `:8000`, frontend on `:5173`.
4. **Pick up work only from GitHub Issues.** Assign the issue to yourself before you start.
5. **Ask a senior** when anything on this page is unclear. Don't guess on rules.

---

## 2. Company rules and guidelines

### General
- Keep **all technical documentation in GitHub**, either in the repo (`README.md`, `CLAUDE.md`, docs) or in this wiki. Nothing lives only on a local machine or in chat.
- **Track all work with GitHub Issues.** Every branch and PR must link to an issue.
- **Keep the required backups** of data, and use **sandbox testing** for any change that touches the database, deployment or external services. Never test against production data.

### Git discipline
- Never commit directly to `main`. Create a branch per issue, for example `feature/<issue-no>-short-name` or `fix/<issue-no>-short-name`.
- Make small, focused commits with clear messages.
- Never commit secrets (`.env`, API keys, passwords).
- Never force-push to shared branches.
- Keep your branch up to date with `main` before raising a PR.

---

## 3. AI usage rules

### Which tool to use
| Task | Tool |
|---|---|
| Small code improvements (initial stage) | **Antigravity** |
| Complex tasks: multi-file changes, design, debugging, reviews | **Claude**, with the use case and reason documented (see below) |
| Prompt optimization | A **local or deployed open-source model**, never Claude |

### Rules for Claude
1. **Use Claude only for company tasks.** No personal or unrelated use.
2. **Use only the Claude access and permissions the company has granted you**, through the company account. Don't use personal accounts for company work.
3. **Don't write prompts for Claude directly.** First optimize the prompt with an external open-source model (local or deployed), then use the optimized prompt in Claude. This saves tokens and gives better results.
4. **The daily limit is 15 Claude prompts.** If you need more, ask a senior for approval and give a clear reason **before** going over the limit.
5. **Track every prompt and its result**: record the optimized prompt, a short summary of the result, and the linked issue (for example as a comment on the GitHub Issue).
6. **Avoid wasting tokens.** Give focused context, avoid repeated or vague prompts, and start a fresh session for unrelated tasks.
7. **Document complex-task usage.** When you use Claude for a complex task, write the use case and the reason in the issue or PR description.

### Offers and benefits
If an offer or benefit gives AI tool access at no extra cost (for example, a telecom provider like Jio bundling an AI subscription), you are encouraged to use it **for learning and non-confidential work**. Company code and data still go only through company-approved access.

---

## 4. Claude Code setup

1. **Install** Claude Code (CLI or the VS Code extension) and sign in with the **company account** (`/login`). Use `/status` to confirm which account is active.
2. **Project instructions:** `CLAUDE.md` in the repo root is loaded automatically. Don't edit it without a PR.
3. **Settings files:**
   - `.claude/settings.json`: shared project settings. Committed, and changed only via PR.
   - `.claude/settings.local.json`: your personal overrides. Not committed.
   - `~/.claude/settings.json`: your user-level settings.
4. **Required permission baseline.** Your settings must at least block secrets and dangerous git commands:

   ```json
   {
     "permissions": {
       "deny": [
         "Read(./.env)",
         "Read(./.env.*)",
         "Read(./backend/.env)",
         "Bash(git push --force:*)",
         "Bash(git reset --hard:*)"
       ],
       "ask": [
         "Bash(git push:*)",
         "Bash(git commit:*)"
       ]
     }
   }
   ```

5. **Don't use bypass modes** (for example `--dangerously-skip-permissions`) on company repositories.
6. **Check usage** with `/cost` during the day and `/session-report` at the end of the day.

---

## 5. Daily session report

- At the end of **every working day**, run `/session-report` in Claude Code.
- Add the summarized report to the **[Claude Usage Audit](Claude-Usage-Audit)** page under a heading with the date and your name, using the same format as the existing entries.
- Don't include secrets or customer data in the report.

---

## 6. Pull request process (critical PRs)

The senior maintains a **PR testing prompt file (`.md`) in the project repository** and updates it at each stage. Always use the **latest version** of this file for testing, PR review and related tasks. Ask a senior if you don't know its current path.

Before raising each **critical PR**:

1. **Pull the latest** `main` and the latest version of the PR testing `.md` file.
2. **Run the prompts in the `.md` file** against your branch to test it.
3. **Do a branch-wise comparison** against `main`:
   ```bash
   git fetch origin
   git diff --stat origin/main...HEAD
   git diff origin/main...HEAD
   ```
4. **If the AI finds any issue,** fix it, then **repeat the branch comparison and the tests** until no issues remain.
5. **Raise the PR**, which must have:
   - a link to the GitHub Issue
   - a summary of the changes and how they were tested
   - the AI use case and reason, if Claude was used
6. Get a senior's review before merging.

---

## 7. Quick checklist

- [ ] AI training completed and access granted
- [ ] Working from an assigned GitHub Issue on its own branch
- [ ] Prompts optimized with an open-source model before use in Claude
- [ ] Within the 15-prompt daily limit, or a senior has approved more
- [ ] Prompts and results tracked
- [ ] Sandbox tested, and backups in place where needed
- [ ] PR testing `.md` run, branch comparison clean
- [ ] Session report submitted for today
