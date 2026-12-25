# harish-agent-skills

Personal shared AI agent skills and standing guidelines repository for **Antigravity**, **Codex**, and **OpenCode** across all machines.

This repository centrally maintains your custom workflows, standing guidelines (`AGENTS.md`), and engineering runbooks. With a single install script, everything is symlinked so that any `git pull` instantly updates all three AI tools.

---

## Repository Structure

```text
harish-agent-skills/
├── install.sh                          # Symlinks all skills and AGENTS.md into Antigravity, Codex, and OpenCode
├── README.md                           # Setup, sync, and core usage guide
├── AGENTS.md                           # Universal standing engineering rules (scope, git, brainstorm, verification)
├── SKILLS.md                           # Crisp catalog for each skill (what it does, triggers, examples)
└── skills/
    ├── fermion-rca/                    # Fermion production RCA workflow (CW, SFU, Sentry, DB)
    ├── pr-walkthrough/                 # Interactive PR learning (Problem -> Cause -> Fix)
    ├── pr-review/                      # Review PRs/diffs with first draft & confirmed inline comments
    ├── brainstorm/                     # Align on problem & solution before writing code
    ├── build-with-me/                  # Interactive 1-step-at-a-time pair programmer
    ├── debug-bug/                      # Systematic debugging loop for hard bugs & regressions
    ├── spec-driven-implementation/     # Spec-first workflow (PRODUCT.md / TECH.md)
    ├── feature-audit/                  # Audit existing/merged features against requirements
    ├── skill-gap-discovery/            # Detect recurring missing skills and suggest installing
    └── find-skills/                    # Search & discover installable agent skills
```

---

## 1. Setup on Any Computer

Clone the repository and run `install.sh` once:

```bash
git clone git@github.com:HarishV14/harish-agent-skills.git ~/harish-agent-skills
cd ~/harish-agent-skills
chmod +x install.sh
./install.sh
```

This symlinks:
1. Every skill directory in `skills/` to:
   - `~/.gemini/config/skills/` (Antigravity)
   - `~/.codex/skills/` (Codex)
   - `~/.config/opencode/skills/` (OpenCode)
   - `~/.agents/skills/` (Shared agents directory)
2. `AGENTS.md` standing rules to:
   - `~/.gemini/config/AGENTS.md`
   - `~/.codex/rules/AGENTS.md`
   - `~/.config/opencode/AGENTS.md`

---

## 2. Syncing & Updating Across Machines

Because `install.sh` uses **symlinks** instead of copying files:

- **When you update existing skills or AGENTS.md:**
  ```bash
  cd ~/harish-agent-skills && git pull
  ```
  *(All tools see the updates immediately without re-running `install.sh`.)*

- **When you add a brand-new skill directory:**
  ```bash
  cd ~/harish-agent-skills && git pull && ./install.sh
  ```
  *(Creates symlinks for the new skill directory.)*

---

## 3. How to Use Skills in Agent Chat

You can invoke skills in any of the three agents:
- **Antigravity / OpenCode:** Mention the skill name or describe the task (e.g., `Use the <skill-name> skill to...`).
- **Codex:** Mention `$<skill-name>` or describe the task (e.g., `$<skill-name> ...`).

---

## 4. Skills Catalog

For a concise summary of what each skill does, when it triggers, and chat command examples, see:

👉 **[SKILLS.md](./SKILLS.md)** (Full catalog of all 10 skills).
