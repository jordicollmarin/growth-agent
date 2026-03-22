# Career Path

This folder contains the competencies and expectations for your current role and the role you want to grow into. The AI agent uses these files to compare your logs, feedback, and objectives against the target role -- identifying gaps and suggesting actions.

## How to set it up

1. **Find a career framework** that fits your role. A good starting point is [progression.fyi](https://progression.fyi), which has 75+ public frameworks from companies across engineering, design, product, data, marketing, operations, and more.
2. **Create a JSON file** in this folder with the competencies and what's expected at each level. See `example-competencies.json` for inspiration.
3. **Update the `AGENTS.md` file** to point to your JSON file and specify your current role and target role.

## About the JSON structure

There is no mandatory format. What matters is that each role and its competencies are well defined so the AI agent can understand the gap between where you are and where you want to be.

The `example-competencies.json` file uses a simple structure based on [Etsy's Engineering Career Ladder](https://etsy.github.io/Etsy-Engineering-Career-Ladder/), with three levels (junior, career, senior) and five competencies. Your file can look completely different -- use whatever structure makes sense for your role.

## No framework for your role?

That's okay -- many roles don't have a public career framework available. Here's what you can do:

**Talk to your manager.** Ask them to describe what is expected of you in your current role -- what does success look like day to day? What skills and responsibilities should you be demonstrating consistently? Then ask about the next role in your career ladder (or any role you want to move into): what changes? What new expectations come with it? What would you need to demonstrate to be ready for that step?

Write down the key skills and responsibilities for both roles, describe what's expected at each level, and save it as a JSON file in this folder. Even a simple list of 5-10 items is enough for the AI agent to work with.
