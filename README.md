# resume-job-fit-screening-site-notes

This repository stores public, reusable site-access notes for the `resume-job-fit-screening` skill.

It is intentionally separate from the skill repository so that:

- site-note updates can move faster than skill releases
- contributors can focus on note quality without touching skill logic
- users can sync new notes without reinstalling the skill

## Repository Layout

```text
.
├── index.json
├── site_notes/
│   ├── alibaba.md
│   ├── bytedance.md
│   ├── feishu.md
│   ├── kuaishou.md
│   ├── meituan.md
│   └── xiaohongshu.md
├── README.md
├── LICENSE
└── .gitignore
```

## What Belongs Here

- public-safe site notes with YAML frontmatter
- reproducible access methods
- no private cookies, tokens, or personal headers

## Rebuild `index.json`

Use the skill repository's manifest builder:

```bash
python ~/.codex/skills/resume-job-fit-screening/scripts/build_site_note_manifest.py \
  ./site_notes \
  --output ./index.json
```

## Contribution Rules

- every note must pass `validate_site_note.py`
- only public-safe notes should be merged
- notes that require login state or personal credentials should stay local and must not be committed here
- update `index.json` whenever notes change

## Consumer Configuration

The skill runtime should point to:

```text
https://raw.githubusercontent.com/<github-user>/resume-job-fit-screening-site-notes/main/index.json
https://raw.githubusercontent.com/<github-user>/resume-job-fit-screening-site-notes/main/
```
