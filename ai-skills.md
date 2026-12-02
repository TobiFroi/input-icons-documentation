---
title: "AI Skills"
layout: default
nav_order: 11
---

# AI Skills

Input Icons comes with **AI Skills**: instructions that help AI assistants and coding agents work with Input Icons the way it is meant to be used. With them, an agent knows how to run the setup, which component to use for a request, which settings matter, and how to check its own work, instead of guessing.

The skills are Markdown files (`SKILL.md`) in the folder `Assets/TobiFroi/InputIcons/AI/Skills`, one folder per topic:

| Skill | Covers |
|---|---|
| `input-icons-setup-and-overview` | Installing, the setup wizard, the Project Status page, files and example scenes, and an overview of the other skills (start here) |
| `input-icons-display-prompts` | Sprite, Image and Text Prompts, style tags, animated prompts, localization |
| `input-icons-interaction-prompts` | Tap, Hold, Mash and Timing Prompts and Interactables |
| `input-icons-prompt-sequences` | Quick time events and combos |
| `input-icons-tutorials-and-hints` | Tutorial Prompts, Button Hint Bar, Press Any Button |
| `input-icons-rebinding` | Rebind buttons, saving rebinds, player profiles, generated C# classes |
| `input-icons-multiplayer-and-devices` | Local multiplayer, Steam Input, mobile and device graphics |
| `input-icons-customize-icons` | Own icon sets, pressed sprites, sprite quality, memory optimization, Addressables |

## Using the AI Skills

- **Unity AI Assistant** finds the skills in your project. Depending on your settings, you might have to allow them first (Preferences → AI → Skills).
- **Other AI agents** (e.g. Claude Code, Codex or Cursor): point your agent to the skills folder, for example with *"Read the skills in Assets/TobiFroi/InputIcons/AI/Skills before working with Input Icons"*, or copy the skill folders into the skills folder of your agent (e.g. `.claude/skills` or `.agents/skills` in the root folder of your project).

Example requests the skills are made for:

- "Set up Input Icons for my PlayerControls actions."
- "Show the jump button icon in the top right corner of the HUD."
- "The player should hold E near the chest to open it."
- "Cutscene QTE: press jump, then hold interact, then mash attack."
- "Make a controls menu where I can rebind jump, interact and attack."
- "Every player should see the buttons of their own controller."

The skills are updated together with Input Icons and describe the version they come with. If Input Icons is in a different folder (e.g. `Assets/InputIcons` in older projects), the skills are in its `AI/Skills` subfolder. As always with AI tools, review the changes an agent makes before you keep them.
