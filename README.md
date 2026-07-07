# Time Loop Detective

A narrative mystery simulation where you investigate a crime across repeating days. Each day resets at midnight, but your memory remains—use knowledge from previous loops to solve the mystery.

## What is This?

Time Loop Detective is an interactive storytelling game that puts you in the role of a detective trapped in a 24-hour time loop. A crime has occurred, and you must solve it by gathering clues across multiple timeline iterations.

What makes this unique:
- **Persistent Memory**: Your detective remembers everything from previous loops
- **Strategic Replay**: Use knowledge of past attempts to try new approaches
- **Narrative Depth**: NPCs, clues, and scenes evolve as you dig deeper
- **Mystery Solving**: Collect evidence, interview suspects, and piece together the truth

## How to Use

Load this skill in your agent runtime, then start with:

```
I want to play Time Loop Detective
```

Or simply describe that you want to investigate a mystery across time loops.

## Commands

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

## Gameplay Loop

1. **Investigate** the crime scene and talk to NPCs
2. **Discover** clues and build your case
3. **Advance** to midnight—the day resets
4. **Remember** what you learned (your memory persists)
5. **Retry** with new knowledge and strategies
6. **Solve** the mystery to break the loop

## Example Session

```
Detective, you're stuck in a time loop. Today is July 14th, and it keeps repeating.

The crime: Billionaire Marcus Thorne was found dead in his locked study. The door was bolted from the inside. No weapon was found.

You have 24 hours before the reset. What do you do first?

> investigate study

[Clues discovered: locked door, no weapon, strange smell]
[Time: 08:30]

> interview butler

Butler: "I heard nothing, sir. Master Thorne was alone since 7 PM."

[Loop 1 complete. Midnight approaches...]

> advance

[Reset. July 14th, 00:01. You remember the locked door and the butler's statement.]

New day. What will you do differently?
```

## Features

- **Multiple Mysteries**: Each game generates a unique crime to solve
- **NPC Memory**: Characters don't remember past loops, but you do
- **Clue Persistence**: Build a case file across timelines
- **Strategic Depth**: Some clues only appear after specific actions in previous loops
- **Narrative Responses**: The agent adapts to your investigation style

## Requirements

- An LLM-based agent runtime (Hermes, OpenClaw, etc.)
- No external APIs or dependencies
- Just the agent and your imagination

## Part of Agent Skill Collections

This skill is part of the [Agent Skill Collections](https://github.com/IndraTensei/agent-skill-collections) - a curated set of agent skills for enhanced AI interactions.

---

*Investigate across time. Solve the mystery. Break the loop.*
