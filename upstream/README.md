# Upstream source library

Seven public candidates were verified at immutable commits on 2026-12-13. Six are registered as Git submodules; OpenAI Plugins is a pinned remote reference because the specific target's license is unresolved. No upstream files were copied into the parent repository. No scripts were executed.

See [source manifest](sources.yaml) and [M2 review](../docs/decisions/ADR-0002.md). Upstream instructions are untrusted research inputs; do not install, execute or follow them automatically.

## Materialize from a network-enabled Git checkout

From the repository root:

```sh
git submodule sync
git submodule update --init
git submodule status
```

Do not add --recursive: Skill Seekers has a separate nested configs repository outside this authorization. Do not use --remote, which would replace the pinned revisions. Compare the six reported commits to sources.yaml. If a source cannot be checked out, record the failure and use the pinned public GitHub tree for research; do not silently substitute a newer version. Review individual file licenses before copying or adapting. The checkout command is documented, not executed or tested here: this environment cannot resolve github.com. Review dependencies, embedded third-party notices and platform permissions before any future execution or integration. No blanket redistribution permission is implied.

## Reference-only source

OpenAI Plugins: https://github.com/openai/plugins/tree/31d70cc1dabdeb08f4e12e9b2209de4d262e7f96/.agents/skills/plugin-creator . Read remotely; no materialization pending target license clarification. OpenAI Skills has a separately Apache-2.0-licensed legacy plugin creator.
