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

## Install In Codex

Install a provider skill from this public repo by selecting its folder path:

```sh
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo mandarBadve/icon-repo-skills \
  --path lucide-repo
```

Restart Codex after installing new skills.

## Install In Claude Code

Claude Code can use the same `SKILL.md` folder structure. Install a provider skill by cloning this repo and copying the provider folder into Claude's skills directory:

```sh
git clone https://github.com/mandarBadve/icon-repo-skills.git /tmp/icon-repo-skills
mkdir -p ~/.claude/skills
cp -R /tmp/icon-repo-skills/lucide-repo ~/.claude/skills/lucide-repo
```

Then invoke it in Claude Code:

```text
/lucide-repo inspect lucide-icons/lucide and tell me where React icon runtime behavior lives
```

`agents/openai.yaml` is Codex-specific metadata; Claude Code can ignore it.

## Adding Providers

Add one folder per provider. Each folder must contain its own `SKILL.md`; optional `agents/`, `references/`, `scripts/`, or `assets/` folders can be added when useful.

Recommended provider skill names:

- `heroicons-repo`
- `phosphor-repo`
- `simple-icons-repo`
- `fontawesome-repo`
- `tabler-icons-repo`
- `material-symbols-repo`
