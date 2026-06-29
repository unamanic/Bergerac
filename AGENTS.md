# AGENTS.md

Guidance for AI coding agents working on Bergerac.

## Project Overview

Bergerac is an open source desktop application for co-authoring fiction with AI. It centers on reusable ghostwriting personas: author profiles, style guides, story premises, outlines, character casts, and Markdown prose.

Bergerac should use Pi agent for agentic flows and provider/model registration. Keep Bergerac focused on the product experience, local project model, fiction-specific workflows, and GUI.

## Current Status

The project is early-stage. Prefer small, well-documented changes that establish clear structure and can be revised as the architecture develops.

## Product Principles

- Support multiple author profiles and style guides.
- Allow each author to have multiple books or stories.
- Store actual prose in Markdown.
- Treat premise/theme docs, outlines, character casts, and chapter/section plans as first-class story artifacts.
- Ground AI actions in selected author profile, style guide, story context, chapter outline, character cast, and relevant prose.
- Keep the human writer in control. AI should assist, suggest, draft, revise, and analyze; it should not silently overwrite user work.

## Architecture Principles

- Keep Pi-specific integration behind a Bergerac-owned abstraction.
- Do not let the agent runtime own Bergerac's data model.
- Prefer domain-specific tools for agent access, such as reading story context, updating outlines, creating characters, revising Markdown, and summarizing chapters.
- Favor portable, local-first storage that remains understandable outside the app.
- Keep generated prose and user-authored prose easy to distinguish when relevant.

## Contribution Expectations

- AI-assisted contributions are welcome.
- All changes must be reviewed, understood, and manually submitted by a human contributor.
- Keep changes focused and easy to review.
- Update documentation when changing setup, architecture, behavior, or project structure.
- Include tests or validation notes when practical.
- Avoid introducing third-party code or assets unless their licenses are compatible with Apache-2.0.

## Style Guidelines

- Prefer TypeScript when adding application code.
- Prefer clear names over clever abstractions.
- Keep comments rare and useful; explain non-obvious decisions rather than restating code.
- Use Markdown for prose-oriented project documents.
- Use ASCII by default unless a file already uses Unicode or the content requires it.

## Git Hygiene

- Do not rewrite history unless explicitly asked.
- Do not revert user changes unless explicitly asked.
- Before making broad edits, inspect the current tree and avoid touching unrelated files.

## License

Bergerac is licensed under the Apache License, Version 2.0. New contributions should be compatible with Apache-2.0.
