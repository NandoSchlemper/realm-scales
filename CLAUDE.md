# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Scales of The Realm** — A turn-based political and combat fantasy RPG driven by Utility AI, probabilistic decision-making, and systemic world consequences.

- **Engine:** Godot 4 (GDScript)
- **Current State:** Pre-development / scaffolding phase — no Godot project files or code exist yet
- **Core Pillars:**
  - Mathematical Decision-Making: NPC actions evaluated through utility functions and probability distributions
  - Weighted Influence: Character political/social standing scales how choices impact the world
  - Emergent Narrative: Turn-by-turn world state propagation creates dynamic, unscripted political outcomes

## Repository Structure

```
realm-scales/
├── README.md              # Project overview
├── DOCUMENTATION.md       # Empty documentation placeholder
├── addons/
│   └── godot_mcp/         # Empty Godot MCP addon directory
└── .claude/
    └── commands/          # Empty custom commands directory
```

## Development Setup

Since this is a Godot 4 project that hasn't been initialized yet:

1. **Create the Godot project** in this directory (or a subdirectory):
   ```bash
   # From Godot editor: Project → New Project → select this folder
   # Or create project.godot manually with minimal config
   ```

2. **Required Godot 4 version:** 4.3+ recommended

3. **Language:** GDScript (`.gd` files)

## Common Commands (once project exists)

```bash
# Run the game from command line
godot --path . --headless

# Run with editor
godot --path . --editor

# Export (when ready)
godot --path . --headless --export-release "Windows Desktop" build/windows/game.exe
```

## Architecture Notes (Planned)

Based on the README's core pillars, the architecture will likely include:

- **Utility AI System:** Scoring/evaluation functions for NPC decision-making
- **Probabilistic Engine:** Weighted random selection from utility scores
- **World State Manager:** Turn-based propagation of consequences
- **Influence/Standing System:** Political/social weight calculations
- **NPC Controller:** Agents that query utility AI and execute actions

## Key Files to Create (Priority Order)

1. `project.godot` — Godot project configuration
2. `scripts/utility_ai.gd` — Core utility evaluation logic
3. `scripts/npc_controller.gd` — NPC decision-making loop
4. `scripts/world_state.gd` — Turn management and consequence propagation
5. `scripts/influence_system.gd` — Political/social standing calculations

## RTK (Rust Token Killer)

This project uses RTK for token-optimized CLI output. Common commands:
```bash
rtk gain              # Show token savings analytics
rtk gain --history    # Show command usage history with savings
rtk discover          # Analyze Claude Code history for missed opportunities
```

## Git Workflow

- **Main branch:** `main`
- **Commit attribution:** Include `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>`
- **PR description:** End with `🤖 Generated with [Claude Code](https://claude.com/claude-code)`