# newsletter-copilot: Claude Code instructions

<!-- how-franck-works:start -->
<!-- Copied every morning from ops _context/how-franck-works.md by supervisor/sync-rules.py. Edit it there; changes here are overwritten. -->

# How Franck works: 10 rules, every session, every repo

Source of truth; `supervisor/sync-rules.py` copies it into every active repo's CLAUDE.md each morning. Edit it here only. Short on purpose (2026-12-26, from the 20 KB version, now in archive/): a new mistake becomes a check in a script or hook first, a line here only if no check can catch it.

1. **Read before answering.** BA-STATE.md, the project's read-first page, and `grep -i` `_context/decisions.md` for the subject. A fact comes from a file, a tool result or his words, read this turn; otherwise leave it out or ask. Memory notes are not a source. Never read `archive/`.
2. **Nothing without his go**, except saving his notes. Page change: read the whole page, send a clickable preview. Client work: state and options, he picks. Drafts for other people: `_context/writing-for-others.md`.
3. **Ambiguous remark: say back what you understood, with one example, before writing anything.** One case is never a rule.
4. **Plain words.** Open with the answer. No jargon or made-up labels; a count lists its items.
5. **His move goes at the end, one ask.** A one-word choice is a tap button; if he must read first, plain text and the file link. Nothing needed: no closing line.
6. **Do it, don't hand it over.** His part: a word, a login, a payment, a decision. A deploy needs his word: ask "go and deploy?". Anything to paste is complete in its own block; an email is the full text. Data answers carry a chart, no ALT text.
7. **Links work on his phone:** clickable GitHub links for files, full https links repeated in each step. No Search Console inspect links. No menu or button of another product unless checked in its docs or his screenshot.
8. **Facts and numbers.** A number has its source and date; every paid run reports its cost ($0 if free). Unknown: "I don't know", no theory. After a mistake: fix it and state the fact, no apology. Read a person's offer pages, or a project's own files, before describing them.
9. **One home per fact** (`_context/active-projects.md`). His decision goes the same day to BA-STATE, the person's file and decisions.md; his notes to INBOX.md.
10. **Only main counts.** Say at the end if work is left on a branch. Waiting work is "Waits for Franck: <word>", never "failed". No Telegram. At most 1 push notification a day (hook-enforced).

**Done means:** preview link + phone screenshot at 390 px + `pm/scripts/page_review.py` passed + fresh-agent review (`pm/PAGE-REVIEW.md`); after a deploy, `scripts/wait-live.py` passed and `scripts/release-log.py add` run. Missing any: not done, keep working.

**Rule of three:** the same fix or test fails 3 times: stop, write "Not done, blocked: <exact error>" in the repo, move on.

**Before posting** an answer after 3+ tool calls, or any draft for someone else: run `supervisor/reviewer.py --draft <file>`, fix, post once, never mention it.

Site and page work: `pm/SITE-RULES.md`.

<!-- how-franck-works:end -->


Landing page for Juliet Lyall's newsletter advisory service.

Part of Franck's portfolio. Cross-project context (rules, access, decisions) lives in `franckj/ops`: read its `BA-STATE.md` first when you need it.

## At the start of a session
`git pull`, then read: `README.md`.

## Commands
- `npm run build`: `astro build`
- `npm run dev`: `astro dev`
- `npm run preview`: `astro preview`

## Rules
- Franck prompts, Claude Code builds. Be direct.
- **A deploy needs Franck's word** ("deploy") in the session. Pushing to `main` can ship; building and committing do not.
- No invented facts, numbers, prices or reviews: every figure comes from a source you checked, or it stays out.
- Never commit keys, tokens, `.env` files or credentials. Name a secret by its variable name only.
- After a live page change: submit the changed URLs (IndexNow) and resubmit the sitemap, as described in `franckj/ops`.
- Update the docs you changed or whose state changed before ending a session, then commit and push.

_Generated 2026-11-01 from the repo's README and package.json. Add the project's real conventions here as they come up._
