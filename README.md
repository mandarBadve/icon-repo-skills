# Icon Repo Codex Skills

This repository contains Codex skills for working with icon-library repositories.

Each provider lives in its own skill folder. The first provider is Lucide; more providers can be added later without changing the existing skill.

## Contents

```text
icon-repo-skills/
├── README.md
├── lucide-repo/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       └── repo-map.md
├── heroicons-repo/
│   └── SKILL.md
├── phosphor-repo/
│   └── SKILL.md
└── simple-icons-repo/
    └── SKILL.md
```

Current skills:

- `lucide-repo/`: work safely in `lucide-icons/lucide`.

## Intended Use

Install the provider skill you need into Codex, then invoke it by name while working on that provider repository:

```text
Use $lucide-repo while working on lucide-icons/lucide.
```

These skills are intentionally stored outside the upstream icon repositories so they can be versioned, tested, and installed independently.

## Adding Providers

Add one folder per provider. Each folder must contain its own `SKILL.md`; optional `agents/`, `references/`, `scripts/`, or `assets/` folders can be added when useful.

Recommended provider skill names:

- `heroicons-repo`
- `phosphor-repo`
- `simple-icons-repo`
- `fontawesome-repo`
- `tabler-icons-repo`
- `material-symbols-repo`
