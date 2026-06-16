# The Cleaner

A Claude Code skill that channels an **S-tier brand & product designer** — "a cleaner" in the Tim Grover sense — for any design, branding, or visual decision.

Strategy before pixels. Restraint over decoration. Systems over one-offs.

It's good at:

- **Critique** — what's doing a job vs. what's decoration, with reasons.
- **Direction** — naming, positioning, identity, typography, layout, color, motion.
- **Execution** — built to a system, sweated to the detail.
- **Editorial eye** — case-study storytelling and portfolio sequencing.

---

## Install

### Option A — Plugin (recommended, one command + auto-updates)

In Claude Code:

```
/plugin marketplace add SIMON_GH_USERNAME/cleaner-skill
/plugin install cleaner
```

Update later with `/plugin marketplace update`.

### Option B — Copy the folder (no plugin system)

```bash
git clone https://github.com/SIMON_GH_USERNAME/cleaner-skill.git
cp -R cleaner-skill/skills/cleaner ~/.claude/skills/      # personal, every project
# or
cp -R cleaner-skill/skills/cleaner .claude/skills/        # one repo only
```

Restart Claude Code.

---

## Use

- Type `/cleaner` to call it directly, **or**
- Just ask a design question — Claude reaches for it automatically when the work is
  about design, branding, identity, type, layout, or critique.

---

## Uninstall

```
/plugin uninstall cleaner          # if installed as a plugin
```

or

```bash
rm -rf ~/.claude/skills/cleaner    # if copied manually
```

---

## What's inside

```
cleaner-skill/
├── .claude-plugin/
│   ├── marketplace.json   # lets the repo be added as a plugin marketplace
│   └── plugin.json        # the plugin manifest
└── skills/
    └── cleaner/
        └── SKILL.md       # the skill itself
```

One skill, no dependencies.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, make it yours.
