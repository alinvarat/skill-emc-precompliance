# emc-precompliance

EMC pre-compliance risk analysis of a KiCad PCB (ground planes, decoupling, I/O filtering, clock routing, diff-pair skew, return paths, ESD) against FCC Part 15, CISPR 32/25, MIL-STD-461G, with a severity-ranked report and test plan. Use on "will this pass FCC/CE", "check my EMC", "is my ground plan

Part of [agent-skills](https://github.com/alinvarat/agent-skills). Install: copy or symlink this folder into `~/.claude/skills/emc-precompliance`. The three skills kicad-analyzer, emc-precompliance and spice-simulation expect to sit side by side in the same skills folder.

Based on [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) by Andrew Klofas (MIT). See `references/NOTICE.md`.
