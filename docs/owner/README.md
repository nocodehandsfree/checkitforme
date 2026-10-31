# owner/ — the owner's docs. Plain English, no code.
| Doc | What it is |
|---|---|
| **`docs/STATE.md`** | Your single source of truth: what's live, what's parked, what's waiting on you, what's next. Read this first. |
| `new-chat-prompts.md` | Copy-paste lines to start any agent chat (named by task), plus the 3 habits that keep a chat from dying |
| **The book** → https://checkitforme.readme.io | The whole business explained, no code — how the system works, plans, and FAQs |
| **How agents reply to you** | The reply lock is OFF (you turned it off 08-08 to move quicker). No checker reads a reply now, agents just write plainly. The old machinery is untouched on disk: `.claude/output-styles/check-owner-reply.md`, `scripts/check-reply.sh`, `.claude/hooks/reply-lock.py`. Ask any chat to turn it back on and it is two lines in `.claude/settings.json`. |
