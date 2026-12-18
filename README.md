# Brain Programming Mentor (Claude Skill)

A Claude skill built from "The Brain Programming Trick They Never Taught You: Identity Systems Report." It turns the report into an interactive mentor that helps you make good behavior automatic through triggers, environment design, and small loops.

## What it does
- Interviews you about your routine, environment, and the moments where you usually fail
- Finds friction points: vague triggers, a distracting environment, decision overload, oversized actions
- Builds a system of up to 3 changes: trigger statements, environment redesign, decision audit, night-before priming, friction map, fallback rule
- Reviews what worked on follow-up sessions and fixes the system, not you
- Ends each session with written triggers, a check-in, and a reflection question

## The three ideas
1. **The superficial motivation trap:** willpower fades; defaults take over
2. **The identity loop:** small repeated actions build beliefs about capability
3. **Installing automatic pathways:** clear triggers, environment design, and fewer decisions

## How it differs from the Echo Loop skill
`echo-loop-identity-mentor` focuses on identity statements and the Echo Loop (minimum action, echo phrase, scale rule). This skill focuses on triggers, environment, and decision design. They work well together.

## Installation
1. Put `SKILL.md` in a folder named `brain-programming-mentor/`.
2. Zip the folder or upload `SKILL.md` where you manage skills in Claude (Settings, then Skills).
3. Enable the skill.

## Example prompts
- "I can't start studying even when I plan to. Design my trigger and desk setup."
- "My phone ruins my focus. Help me redesign my environment."
- "Build a night-before checklist for a 6 a.m. study session."
- "Which decisions should I automate to stop overthinking?"

## Design choices
- Terms like "neural pathways" and "subconscious programming" are treated as metaphors for habit automation. The skill avoids claiming specific brain mechanisms or guaranteed rewiring.
- "Impenetrable identity" is dropped in favor of sustainable consistency, with flexibility for exams, illness, and travel.
- The skill points to professional support for compulsions, addiction, or severe low mood.

## Customizing
- Add your own anchors (prayer times, classes, meals) to the trigger examples.
- Add a `references/` folder with sample trigger cards for study, fitness, and coding.
- Adjust tone or add Bangla phrases.
