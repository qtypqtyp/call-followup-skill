# call-followup

Claude Code skill for writing structured sales-call follow-up emails. Generates the email, then auto-copies a rich-text HTML version to your clipboard so you can `Cmd+V` it straight into Gmail with live hyperlinks, sans-serif font, numbered action items, and bullet recap sections.

Built for Oversecured's sales workflow but the template is generic — fork and adapt the product copy in `SKILL.md`.

## What's in here

- `skill/SKILL.md` — the skill definition (template, formatting rules, HTML output spec)
- `bin/gmail-copy` — macOS helper that converts HTML on stdin to RTF and puts it on the clipboard

## Install

macOS only (uses `textutil` + `pbcopy`).

```bash
# 1. Drop the skill into Claude Code
mkdir -p ~/.claude/skills/call-followup
cp skill/SKILL.md ~/.claude/skills/call-followup/

# 2. Drop the clipboard helper into your PATH
mkdir -p ~/bin
cp bin/gmail-copy ~/bin/
chmod +x ~/bin/gmail-copy

# 3. Make sure ~/bin is on PATH (skip if it already is)
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Restart Claude Code. The skill auto-triggers on phrases like "follow-up", "followup", "напиши фоллоуап", "after the call".

## Usage

```
/call-followup <prospect company> <any context>
```

The skill will:
1. Read your call notes / transcript (configure your own data source in `SKILL.md` — the bundled version expects a localhost meetings board)
2. Write a structured email (Subject + body + rationale)
3. Generate the HTML version and pipe it through `~/bin/gmail-copy`
4. Tell you `✅ Rich-text version copied to clipboard — Cmd+V into Gmail.`

Open Gmail → compose → `Cmd+V`. Done.

## Manual gmail-copy use

You can also use `gmail-copy` standalone for any HTML → Gmail flow:

```bash
echo '<p>Hi <b>there</b>, <a href="https://example.com">link</a>.</p>' | gmail-copy
# Cmd+V into Gmail
```

## Customizing for your product

Edit `~/.claude/skills/call-followup/SKILL.md`:
- **Step 3 (Resources)** — replace the link table with your own URLs
- **Block 4 (About)** — replace the product bullets
- **Block 4b (AI Product)** — drop or adapt
- **Step 1 (Mandatory reads)** — point to your own knowledge-base files

## License

MIT
