# Local Souk OS

AI Operating System for building the curated MENA marketplace — 3 agents that handle seller discovery, buyer intelligence, and launch operations.

## What's Inside

| Agent | What It Does |
|-------|-------------|
| **@seller-scout** | Finds and qualifies Instagram-based MENA sellers, manages onboarding pipeline |
| **@buyer-pulse** | Analyzes buyer demand, tracks diaspora interest, designs growth experiments |
| **@marketplace-launcher** | Designs pilot operations: payments, logistics, commission structure, launch playbook |

## Setup (~10 min)

```bash
git clone https://github.com/polarbaker/local-souk-os.git
cd local-souk-os
npx -y google-workspace-mcp serve
claude
```

Then try: `@seller-scout Find 20 handcraft brands on Instagram in Beirut`

## File Structure
```
local-souk-os/
├── CLAUDE.md
├── .mcp.json
├── README.md
└── .claude/skills/
    ├── seller-scout/SKILL.md
    ├── buyer-pulse/SKILL.md
    └── marketplace-launcher/SKILL.md
```

## Privacy
Everything runs locally. Google Workspace data stays in your account.

---
Built by Gold Star AI — SFE HBS 1257
