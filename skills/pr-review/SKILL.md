---
name: pr-review
description: Review a GitHub PR, branch, or diff with a severity-grouped first draft (without posting), then draft and post/edit inline GitHub comments one by one after explicit user confirmation.
---

# PR Review

Applies whenever the user asks to review a PR, a branch, or a diff.

## Input

Accept a PR URL, PR number, branch name, or local diff from the user.

- For a GitHub PR, fetch only the title, description, head commit SHA, and diff using `gh`:
  ```bash
  gh pr view <PR> --json title,body,headRefOid,baseRefName,headRefName
  gh pr diff <PR>
  ```
- For a local branch or diff, use `git diff <base>...HEAD` (or `git diff`).
- **Never** fetch or read existing PR comments or reviews.

---

## Scope

- Review only the PR diff. Comment only on lines the PR adds or changes.
- Read unchanged code only when it is needed to confirm or reject a finding (for example, a caller or template that the changed code depends on). Never review that unchanged code itself.
- Do not run tests, and do not read or review test files.
- Do not read existing PR comments or reviews. Use only the PR title, the description, and the diff.
- If the user shares a PRD or design doc, check every finding against it before raising it.

---

## Findings

- Raise a finding only after checking it against the real code (for example, every caller or the actual config values). Never guess.
- Drop any finding that does not hold up or does not make sense. Do not include it, even as a question.
- If a problem already existed before the PR, say so and keep it as a suggestion, not a blocker.
- Give every finding a severity:
  - **High**: a real bug or production risk.
  - **Medium**: correctness or security hygiene that could cause trouble later.
  - **Low (nit)**: naming, readability, cleanup, or formatting.
- Judge names for clarity, precision, and consistency with the words the codebase already uses.
- Check design and readability:
  - **Single responsibility**: a function doing several unrelated jobs.
  - **Mixed levels of abstraction**: high-level orchestration steps mixed next to low-level details.
  - **Duplicated logic**: repeated blocks that can share a helper.
  - **Unclear data shapes**: for example, dicts keyed by magic strings instead of clear types or structures.
  - When raising these design/readability findings, show a short refactored version of the code.

---

## First Reply (First Draft)

- Give a short verdict (ready or not, and why), then list the findings grouped by severity, most severe first (**High**, **Medium**, **Low (nit)**).
- **Do NOT post anything to GitHub at this stage.** Do not create a pending review or post any inline comments.
- After presenting the first draft, ask the user if they want to start drafting inline comments one by one (or if they want to skip/drop any findings first).

---

## Inline Comments

- Draft **one comment at a time**. Show:
  1. **File**
  2. **Line range**
  3. **Severity**
  4. **Code being discussed**
  5. **Comment text**
- **Wait for the user to say `post`, `edit`, or `skip` before doing anything.** Never post without an explicit `post`.
- Anchor each comment on the full line range it talks about, not just one line (`start_line`..`line` on `side: "RIGHT"`). GitHub can only highlight lines from one diff hunk; if related code is in another hunk, mention it in the text.
- If the same issue appears in several places, post one comment and list the other line numbers in the text.
- Post as a normal inline comment on the PR's latest head commit (`headRefOid`), **not** as a pending review:
  - Single line:
    ```bash
    gh api repos/{owner}/{repo}/pulls/{pr}/comments \
      -f body="..." \
      -f commit_id="<headRefOid>" \
      -f path="<file>" \
      -F line=<end_line> \
      -f side="RIGHT"
    ```
  - Multi-line range (within one diff hunk):
    ```bash
    gh api repos/{owner}/{repo}/pulls/{pr}/comments \
      -f body="..." \
      -f commit_id="<headRefOid>" \
      -f path="<file>" \
      -F start_line=<start_line> \
      -f start_side="RIGHT" \
      -F line=<end_line> \
      -f side="RIGHT"
    ```
- When the user asks to change a comment that is already posted, edit that comment in place instead of posting a new one:
  ```bash
  gh api -X PATCH repos/{owner}/{repo}/pulls/comments/{comment_id} -f body="..."
  ```
- After each decision (`post`, `edit`, or `skip`), show the next draft.
- When asked, list everything that is still remaining, posted, skipped, or dropped.

---

## Writing Style

- Use simple, everyday English and short sentences. Avoid jargon.
- Be polite and suggest rather than demand: *"Maybe we could ...?"*, *"Could we ...?"*, *"Small suggestion: ..."*.
- Say what is wrong and why, in as few sentences as needed. Leave out extra justification lines and filler such as *"Happy to hear if you had a reason ..."*.
- Add a small code snippet only when it makes the fix clearer. For naming comments, give name options only, without a code example.
- When the best choice is unclear (for example, an exact name or where a file should live), give one or two options and leave the decision to the author (*"or any other place you think fits better"*).
