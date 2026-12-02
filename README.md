# design-suite — a Claude Code plugin

Guided UI/UX design review. Type **`/designcheck`** and Claude asks which
dimensions you want to check (color, UI, typography, layout, motion,
accessibility, writing), then runs the matching skills and compiles one
ranked report.

Bundles 16 design skills by **Jakub Krehel** (https://github.com/jakubkrehel/skills),
distributed under their original MIT license (see
`plugins/design-suite/skills/LICENSE-jakubkrehel`). This repo adds the
`/designcheck` orchestration command and packages everything as an
installable, updatable plugin.

## Install

```
/plugin marketplace add ZohanL/designcheck-plugin      # from GitHub, once pushed
/plugin install design-suite@zohan-design
```

Or from a local clone:

```
/plugin marketplace add C:\Users\ZohanL\Desktop\brain\designcheck-plugin
/plugin install design-suite@zohan-design
```

## Update

```
/plugin marketplace update zohan-design
```

(Pulls the latest from the git source, then Claude Code refreshes the plugin.)

## Usage

```
/designcheck
/designcheck src/App.tsx
```
