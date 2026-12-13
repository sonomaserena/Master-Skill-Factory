# Master Skill Factory — Architecture v0.1

Status: owner-approved foundational architecture, 2026-12-13. Specific implementation mechanisms remain provisional pending research and license review.

## Purpose

An independent skill engineering system that uses an orchestration layer to select, coordinate and combine capabilities derived from multiple skill development frameworks. Intended outputs include reusable skills and platform-specific plugin packages. Target platforms: ChatGPT, Codex and Claude; actual support must be verified.

## Approved logical repository structure

```text
Master-Skill-Factory/
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── .gitignore
├── docs/
│   ├── architecture/
│   ├── roadmap/
│   ├── specifications/
│   └── decisions/
├── upstream/
│   ├── openai-skills/
│   ├── openai-plugins/
│   ├── anthropic-skills/
│   ├── skill-seekers/
│   ├── superpowers/
│   ├── yao-meta-skill/
│   ├── skill-creator-pro/
│   └── sources.yaml
├── research/
│   ├── reverse-engineering/
│   ├── comparative-analysis/
│   ├── capability-matrix/
│   └── methodologies/
├── orchestrator/
│   ├── SKILL.md
│   ├── router.py
│   ├── planner.py
│   ├── pipeline.py
│   └── policies.yaml
├── engines/
│   ├── discovery/
│   ├── creation/
│   ├── synthesis/
│   ├── optimization/
│   ├── evaluation/
│   ├── maintenance/
│   └── packaging/
├── adapters/
│   ├── upstream/
│   ├── chatgpt/
│   ├── claude/
│   └── codex/
├── workflows/
│   ├── create/
│   ├── improve/
│   ├── audit/
│   ├── merge/
│   └── deploy/
├── knowledge/
│   ├── principles/
│   ├── patterns/
│   ├── standards/
│   └── templates/
├── evaluations/
│   ├── benchmarks/
│   ├── datasets/
│   ├── rubrics/
│   └── results/
├── validators/
│   ├── structure/
│   ├── security/
│   └── compatibility/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── end-to-end/
├── registry/
│   ├── catalog/
│   ├── versions/
│   └── dependencies/
├── workspace/
│   ├── drafts/
│   ├── experiments/
│   └── staging/
├── feedback/
│   ├── observations/
│   └── improvement-proposals/
└── dist/
    ├── chatgpt/
    ├── codex/
    └── claude/
```

This is the logical target, not a claim that every path or executable exists. Git does not track empty directories; instantiate subdivisions when they have substantive content. Keep dist and disposable workspace files untracked.

## Responsibility boundaries

| Area | Authoritative responsibility |
| --- | --- |
| docs | Canonical architecture, roadmap, specifications, decisions |
| upstream | Unmodified, version-pinned third-party inputs; source manifest |
| research | Source-specific analysis and comparative evidence |
| knowledge | Approved reusable principles, standards and templates |
| engines | First-party specialized engineering capabilities |
| orchestrator | Planning, routing, coordination, policy enforcement |
| adapters | Platform/upstream interface translation |
| workflows | Composable task sequences calling engines through contracts |
| evaluations | Skill performance evidence and evaluation design |
| validators | Mandatory structural, safety and compatibility checks |
| tests | Factory software correctness |
| registry | Generated skill identities, version and dependency metadata |
| workspace | Local drafts and experiments |
| feedback | Observations and proposed improvements |
| dist | Generated platform-specific outputs |

## Intended flow

Upstream sources -> research -> capability mapping -> adopted knowledge and first-party engines -> orchestrator -> workflows -> evaluation and validation -> registry and packaging. Feedback informs new research and versioned improvements. The orchestrator chooses only relevant engines for a task.

## Engineering rules

Research before implementation. One capability, one authoritative owner. Evidence-driven development with proportionate evaluations. Security, permissions, license compliance and mandatory format checks cannot be traded for a high aggregate score.

## Open design decisions

M2–M5 establish whether each source is adopted, adapted, studied only or excluded; license restrictions; pinned revisions; capability contracts; routing strategy; execution environment; model dependencies; portability boundaries; skill quality rubric; versioning and release procedures. No requirement to use all candidates or to duplicate full upstream repositories. Decisions that materially change approved scope require owner approval. See the roadmap.
