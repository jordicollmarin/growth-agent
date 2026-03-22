# Growth

An AI-powered system for managing your professional growth. It uses AI coding agents to track your performance, manage objectives, analyze feedback, generate performance reviews, and guide your career progression.

## Overview

This project uses Markdown files combined with AI agent instructions to:
* **Track performance:** Log career highlights using the S.B.I. method (Situation, Behavior, Impact).
* **Manage objectives:** Store your OKRs and track their status.
* **Analyze feedback:** Record feedback you receive and generate action points.
* **Generate performance reviews:** Based on your logs, feedback, and objectives -- split into Results and Behaviors.
* **Guide to career progression:** Generate a gap analysis between your current role and your target role.

## Project Structure
* `AGENTS.md` -- AI agent instructions that power the system.
* `data/logs.md` -- Performance highlights in S.B.I. format.
* `data/feedback.md` -- Feedback received, with action points.
* `data/objectives.md` -- OKRs and their status.
* `data/performance_reviews.md` -- Generated performance reviews (Results + Behaviors).
* `data/career_progression.md` -- Gap analysis between your current and target role.
* `career-path/` -- Competency definitions for your current and target roles. See `career-path/README.md` for setup.

## Getting Started

### What you need

This project requires an **AI coding agent** -- a tool that can read and edit local files through conversation. There are several options available, both free and paid:

* [OpenCode](https://opencode.ai) -- Free, CLI-based.
* [Claude Code](https://docs.anthropic.com/en/docs/claude-code) -- CLI-based.
* [Cursor](https://www.cursor.com) -- IDE.
* [GitHub Copilot](https://github.com/features/copilot) -- IDE extension with agent mode.
* [Windsurf](https://windsurf.com) -- IDE.

If you have never used one before, follow the setup guide for whichever tool you choose. Most take less than 5 minutes to install.

### Setup

1. Clone this repository.
2. Set up your career-path files with the competencies for your current and target roles. See [`career-path/README.md`](career-path/README.md) for instructions.
3. Open the project folder in your AI coding agent.
4. The agent automatically reads `AGENTS.md` -- this file tells it how to behave, what files to use, and how to format everything.
5. Start talking to the agent using the examples in the Usage section below.

### About `AGENTS.md`

This file is the core of the project. It defines the AI's role, logging format, review framework, and career progression analysis. You can customize it to match your needs -- change the tone, add new sections, or adjust the review criteria.

## Usage

### Logging Performance
Tell the AI what you did in natural language:
> "Log that I organized a recurrent meeting to share AI knowledge within the team."

The AI rewrites it into S.B.I. format and tags it with relevant competencies from your career-path files.

### Managing Objectives
Add a new objective:
> "Add a new objective: Improve team velocity, In Progress, Reduce cycle time by 20% by end of Q3."

Update an existing one:
> "Update the status of the objective Improve team velocity to Completed."

Add a key result:
> "Add a new key result to the objective Improve team velocity: Reduce average PR review time to under 24 hours, expected by 30-09-2025."

### Recording Feedback
> "Add feedback from Sarah. To the question How is the team communication?, she answered The weekly syncs have improved alignment across the board."

The AI stores the feedback and generates action points.

### Career Progression
> "Check my career progression"

The AI compares your logs, feedback, and objectives against the target role competencies in your career-path files, generating a gap analysis with action points.

### Performance Reviews
> "Create a review"

The AI generates a structured review with:
* **Results:** Rating and evidence for what you achieved.
* **Behaviors:** Rating and evidence for how you achieved it.
