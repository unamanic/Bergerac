# Notional Architecture

Bergerac is a local-first desktop application for co-authoring fiction with AI. The application should separate the fiction workspace and user experience from the agent runtime that powers AI-assisted workflows.

This document describes the initial direction. It is intentionally not final; use it to guide early implementation and revise it as the project becomes concrete.

## Goals

- Provide a desktop GUI for planning, drafting, revising, and organizing fiction.
- Support multiple author personas, style guides, stories, outlines, characters, and Markdown prose files.
- Use Pi agent for provider/model registration and agentic flow execution.
- Keep Bergerac's domain model independent from Pi internals.
- Keep writer-owned content portable, inspectable, and editable outside the app.
- Prioritize a minimal, distraction-free writing experience centered on the manuscript.
- Make navigation and AI assistance available in side panels that can collapse or recede when not in use.
- Prefer a non-technical Markdown editing experience suitable for writers who are not coders.
- Defer timeline, story arc, and other visualization features until the core writing workflow is stable.

## Editor Direction

Bergerac should use an off-the-shelf Markdown editor when possible, provided the license is compatible with the project. The first choice to evaluate is Milkdown because it is Markdown-first, built for a friendlier rich editing experience, and should be more approachable for non-coders than a code-style editor.

The editor should still preserve Markdown as the portable storage format, but the default interface should feel like writing prose rather than editing source text. Raw Markdown access can exist as an advanced or alternate mode if needed.

## High-Level Shape

```text
Bergerac Desktop App
  Renderer UI
    - author profile onboarding
    - style guide builder
    - story dashboard
    - outline and character editors
    - Markdown prose editor
    - agent flow panels

  App Backend
    - workspace/project storage
    - domain services
    - file and metadata access
    - Pi agent integration facade
    - Bergerac-specific agent tools

Pi Agent Runtime
  - provider registration
  - model selection
  - auth/provider handling
  - agent sessions
  - streaming events
  - tool execution
```

## Suggested Repository Layout

```text
Bergerac/
  apps/
    desktop/              # Desktop shell and GUI application
  packages/
    core/                 # Domain model and pure application logic
    storage/              # Local-first persistence adapters
    agent/                # Pi integration, agent tools, and flows
    ui/                   # Shared UI components, if useful
  docs/
    architecture.md
```

This layout may change once the desktop framework and package manager are selected.

## Domain Model

Bergerac's core model should be owned by Bergerac, not by the agent runtime.

```text
AuthorProfile
  - identity, biography, preferences, recurring themes, voice notes

StyleGuide
  - tone, genre conventions, POV, tense, pacing, dialogue style, formatting rules

Story
  - title, author profile, style guide, premise, themes, high-level outline

Character
  - role, motivation, conflict, arc, voice, relationships, continuity notes

ChapterOrSection
  - title, order, summary, detailed outline, notes, Markdown prose path
```

A story should be able to reference one author profile and one or more style guides. The exact relationship can be refined later, but the model must support multiple profiles and reusable style guides.

## Storage Direction

Prefer local-first storage that remains readable outside Bergerac. A hybrid file layout is a good default direction:

```text
workspace/
  authors/
    <author-id>.json
  style-guides/
    <style-guide-id>.json
  stories/
    <story-id>/
      story.json
      premise.md
      themes.md
      outline.md
      characters/
        <character-id>.md
      chapters/
        001-title/
          outline.md
          notes.md
          draft.md
```

Structured metadata can live in JSON. Prose and long-form planning documents should live in Markdown.

A SQLite index may be added later for search, performance, or richer querying, but it should not become the only copy of writer-owned prose.

## Pi Agent Integration

Bergerac should integrate with Pi through a narrow application-owned facade. The UI and core domain packages should not call Pi APIs directly.

```ts
export type AgentService = {
  listProviders(): Promise<ProviderInfo[]>;
  listModels(): Promise<ModelInfo[]>;
  getAuthStatus(): Promise<AuthStatus[]>;
  runFlow(input: RunFlowInput): AsyncIterable<AgentEvent>;
};
```

The concrete implementation can use Pi agent to handle provider/model registration, sessions, streaming, and tool execution.

## Agent Tools

Agent access to Bergerac data should happen through explicit domain tools. This keeps AI flows grounded and prevents the runtime from owning the application model.

Example tools:

```text
read_author_profile
read_style_guide
read_story_brief
read_high_level_outline
read_character_cast
read_chapter_outline
read_chapter_markdown
update_story_premise
update_high_level_outline
update_chapter_outline
update_chapter_markdown
create_character
create_chapter
summarize_chapter
check_continuity
check_style_alignment
```

Tools that modify writer-owned content should be designed for reviewability. Prefer proposed changes, diffs, drafts, or explicit confirmation flows over silent overwrites.

## Agentic Flows

Initial flows should be product-focused and grounded in the domain model:

- Create an author profile through a guided interview.
- Create a style guide from an interview or sample prose.
- Turn a premise into a high-level outline.
- Expand a high-level outline into chapter or section outlines.
- Create or refine the character cast.
- Draft prose from a chapter outline and selected context.
- Revise selected prose against a style guide.
- Summarize chapters into continuity notes.
- Check a story for continuity issues.
- Run an adversarial editor review across a story, chapter, or selected passage.

### Adversarial Editor Flow

Bergerac should support an adversarial editor flow that reviews prose from deliberately critical points of view. The goal is not to rewrite the author's work automatically, but to surface issues the author may want to address.

The flow should look for problems such as:

- continuity errors across plot, character knowledge, timing, setting, and prior events
- loss of human texture, including flat emotional beats, generic reactions, or scenes that feel mechanically generated
- readability issues such as confusing sentences, uneven pacing, unclear stakes, or awkward transitions
- repeated themes, images, phrases, conflicts, or emotional beats that feel accidental rather than intentional
- style guide drift, including tone, point of view, tense, genre expectations, or dialogue conventions

Multiple editor agents should be configurable for the same review. Each editor can use a separate model, prompt, persona, or review rubric so the author receives distinct points of view rather than a single averaged critique. For example, one editor might focus on continuity, another on literary texture, and another on commercial readability.

The output should be reviewable and actionable: issue lists, annotations, severity, evidence from the manuscript, and suggested fixes. Suggested changes should go to the user for approval by default. A later workflow may allow a separate reconciliation agent to combine editor feedback into proposed patches, but that agent should still preserve user control over writer-owned content.

## Desktop Boundary

The desktop shell should provide filesystem access, secure storage for credentials/settings where appropriate, app menus, keyboard shortcuts, and native integration. The renderer should focus on the user experience.

Do not commit to a specific desktop framework in this document. Electron, Tauri, and other JS-capable shells remain options until the first implementation decision is made.

## Open Questions

- Which desktop framework should Bergerac use?
- Should the first storage implementation be plain files only, SQLite plus files, or another local-first approach?
- Should Pi be embedded through an SDK/runtime import or communicated with through an RPC/process boundary?
- How should AI-generated drafts be labeled and reviewed in the UI?
- What is the minimum viable author profile and style guide schema?
