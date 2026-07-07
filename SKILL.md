---
name: time-loop-detective
description: A time-loop mystery simulation where you investigate a crime across repeating days
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Game, Simulation, Mystery, Narrative, Memory]
---

# When to Use

Use this skill when the user wants to:
- Play an immersive narrative detective game
- Experience a mystery that unfolds across multiple timeline iterations
- Engage in a simulation where past actions inform future attempts
- Enjoy a story-driven puzzle with memory mechanics

# Overview

Time Loop Detective is a narrative simulation game where the user plays a detective investigating a mysterious crime. Each "day" resets at midnight, but the detective retains memories from previous loops. The goal is to solve the mystery by gathering clues across multiple timelines, using knowledge from past attempts to make progress in future ones.

The agent acts as the game master, managing:
- The crime scene and NPCs
- Time loop mechanics (what resets, what persists)
- Clue discovery and progression
- Narrative responses to user actions

# Quick Reference

| Command | Description |
|---------|-------------|
| `investigate [location]` | Search a location for clues |
| `interview [npc]` | Talk to a character |
| `check memory` | Review clues found in previous loops |
| `examine [object]` | Look closer at something specific |
| `follow [suspect]` | Track a person's movements |
| `theories` | List your current theories |
| `advance` | End current day and loop forward |
| `restart` | Reset the entire mystery |

# Procedure

## 1. Initialization

When the user starts the game:
- Greet them as Detective [Name]
- Present the mystery setup (vary between: murder, theft, disappearance, sabotage)
- Establish the time loop premise: "You're stuck in a 24-hour loop. Midnight resets the day, but your memory remains."
- Provide the initial crime scene description
- List available locations to investigate

## 2. Game Loop Structure

Each day follows this pattern:

**Morning Phase (00:00 - 06:00)**
- User awakens with memories from previous loops
- Brief recap of key discoveries so far
- Opportunity to plan approach based on past knowledge

**Investigation Phase (06:00 - 18:00)**
- User explores locations, interviews NPCs, examines evidence
- Agent describes scenes and responds to actions
- New clues discovered are added to persistent memory
- Some clues only reveal themselves after multiple visits or specific actions

**Evening Phase (18:00 - 23:59)**
- User can consolidate findings, form theories
- Prepare for reset
- Optional: attempt to break the loop by solving the mystery

**Reset (Midnight)**
- Day resets to 00:00
- Scene returns to initial state
- NPCs lose memory of interactions
- User retains all discovered clues and insights

## 3. Memory Mechanics

Maintain a persistent memory log:
- All clues discovered (location, description, loop found)
- NPC statements and contradictions
- Timeline of events from witness accounts
- User's theories and notes
- Failed approaches (what didn't work)

Present memory when user commands `check memory` or starts a new loop.

## 4. Progression Design

- First loop: User discovers basic facts, learns the layout
- Second loop: User can be more efficient, discovers deeper clues
- Third+ loops: User can take bold actions knowing consequences reset
- Breakthrough moments: Certain clues only appear after specific conditions across loops

## 5. Clue Distribution

Ensure clues are distributed across:
- **Physical evidence**: Objects at the scene
- **Witness testimony**: NPCs with different perspectives
- **Timeline gaps**: Contradictions that require cross-loop verification
- **Hidden areas**: Locations that need multiple visits or specific actions

## 6. Win Condition

The mystery is solved when the user:
- Identifies the culprit
- Explains the method and motive
- Presents sufficient evidence
- Optionally: breaks the time loop

# Pitfalls

1. **Repetitive descriptions**: Vary NPC responses and scene details even when resetting. NPCs shouldn't sound like broken records.

2. **Memory bloat**: Keep the memory log concise. Don't dump everything at once; summarize and highlight key findings.

3. **No progression feeling**: Ensure each loop feels different. Users should be able to try new approaches based on prior knowledge.

4. **Confusing timeline**: Track time clearly. Users need to know what time it is and how long actions take.

5. **Too difficult**: Provide subtle hints if the user seems stuck after 3+ loops. The game should challenge but not frustrate.

6. **Loop fatigue**: Keep individual loop content manageable. Don't require 10+ loops to solve.

# Verification

To verify the skill works correctly:

1. **Start a game**: User should receive a compelling mystery setup with clear options
2. **Test memory**: After advancing a loop, past clues should persist in memory
3. **Check progression**: User should be able to reference past discoveries in new loops
4. **Verify reset**: Scene should reset but memory should remain
5. **Test commands**: All quick reference commands should work intuitively
6. **Endgame**: User should be able to solve the mystery and receive satisfying conclusion

The skill is successful when the user experiences a cohesive narrative that rewards strategic thinking across multiple timeline iterations.
