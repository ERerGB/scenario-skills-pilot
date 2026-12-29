# Independent Scenario native-install pilot

This is an experimental fork of [Scenario skills](https://github.com/scenario-labs/skills), not an official Scenario distribution, marketplace or endorsement. The upstream source remains the authority. No Scenario skill source was altered and no new installation mechanism is introduced.

**Pinned source:** [`skills-v0.67.0`](https://github.com/scenario-labs/skills/releases/tag/skills-v0.67.0), Git commit `e179d186aefa3ea463ab2a36f6dea373b73c01d3` (GitHub verified). The [mirror branch](https://github.com/ERerGB/scenario-skills-pilot/tree/pilot/manga-v0.67.0) points to the original commit; install by the immutable commit, not by the moving branch name. Retain Scenario Inc.'s MIT license and copyright notice. This does not license Scenario's hosted service.

## Reproduce

In separate empty Git project directories (project scope, no global installation):

```sh
# A: native upstream root-only control
DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 npx --yes skills@1.7.4 add scenario-labs/skills#e179d186aefa3ea463ab2a36f6dea373b73c01d3 --skill scenario-mangaka --agent codex --copy -y --json
# B: native upstream explicit candidate set
DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 npx --yes skills@1.7.4 add scenario-labs/skills#e179d186aefa3ea463ab2a36f6dea373b73c01d3 --skill scenario-mangaka scenario-comic-creator scenario scenario-text-overlay --agent codex --copy -y --json
# C: exactly the same set, using this independent mirror
DISABLE_TELEMETRY=1 DO_NOT_TRACK=1 npx --yes skills@1.7.4 add ERerGB/scenario-skills-pilot#e179d186aefa3ea463ab2a36f6dea373b73c01d3 --skill scenario-mangaka scenario-comic-creator scenario scenario-text-overlay --agent codex --copy -y --json
```

For each arm compare the SHA-256 of every file installed under `.agents/skills` with the pinned upstream Git tree; [observed macOS hashes](pilot-file-hashes.json) are included. The native installer is v1.7.4 with npm integrity `sha512-lHZJksE8UImNAr+LL6unqq7jERjdFw5EJasm17srycwL7rXHGdCmgu1L1ttLxUO9i3rdH+QQig+px0icHqLmRw==`.

Observed 2026-12-29: A installed 1 skill and 6 files; B and C each installed 4 skills and 36 files. On macOS, B and C hashes were identical for all 36 files. Independent Linux upstream readback matched all 36 pinned upstream files. Root-only selection did not install the parent or the connection/overlay siblings.

For an explicitly reviewed two-strip manga **planning-only** task, SkillTrace's experimental Collection graph verified `scenario-comic-creator` before `scenario-mangaka`; connection and exact-text overlay remain conditional for production. An intentionally incomplete parent review returned `review_required` with no verification order. The four installed skills are an explicit pilot candidate set, not a universal production closure. Additional siblings depend on task and no hosted Scenario MCP or paid image generation was used.

## Native Agent proof (separate from installation)

A second Linux recipient used native Codex CLI 0.170.0 with the same ordinary planning brief, requested model gpt-6.2-astra and effort high, and ephemeral sessions. Upstream root-only A and mirror-installed B were byte-matched to the prior native installations. Both Agent turns completed without Scenario MCP or paid asset generation.

- A: read the manga root and three reference files; the final plan correctly reported the missing comic creator/lettering/connection skills.
- B: read the manga root, the comic creator and Scenario connection roots, and the same three manga reference files. All six read outputs matched their installed files byte-for-byte. Text overlay was installed but **not read** in this planning task. The plan explicitly used the parent lettering proof gate.
- Both plans ordered the right strip first, used the 2% printed page lettering floor and required manual cell renumbering and cold reading. This is one task with one turn per arm; it demonstrates actual reading and installation boundary, **not a general quality advantage**, semantic closure, backend-model attestation, or full production success.

[Native read receipt with SHA-256 comparisons](pilot-native-read-receipt.json). Prior cloud startup and macOS file reads failed due to those hosts' sandbox limitations; they are not successes. No upstream PR or official release is submitted by this pilot.
