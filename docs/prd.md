# Product Requirements Document

## Product Summary

Bergerac is a local-first desktop application for fiction writers who want AI as a creative partner without giving up control of their work. It helps solo and hobby fiction authors plan, draft, revise, organize, and review stories by breaking large writing projects into progressively more detailed, manageable chunks.

The product should feel like a calm writing environment first, not a developer tool. AI assistance should be available throughout the workflow, but the writer remains the owner and decision-maker.

## Target Users

Primary MVP users:

- Solo fiction authors writing novels or short stories.
- Hobby writers who want help turning ideas into prose.

Future users:

- Serious or professional authors managing larger, more complex projects.

## Core Product Promise

Bergerac lets writers collaborate with AI while staying in control. It organizes a story into small, understandable pieces so the writer can focus on the current task and the AI can work with only the context it needs.

The preferred writing funnel is:

```text
Story Premise -> High-Level Outline -> Act Outline -> Detailed Chapter Outline -> Draft Prose
```

This funnel supports both human focus and AI context management. Bergerac should avoid sending the whole manuscript to the model by default.

## Product Goals

- Provide a simple, non-technical writing environment for fiction authors.
- Support AI-assisted planning, drafting, revision, and review across the full story-development pipeline.
- Keep work organized into progressively more detailed artifacts.
- Maintain strong AI context discipline so agents receive relevant context without unnecessary manuscript bulk.
- Preserve writer ownership through local-first plain files, visible AI changes, and easy reverts.
- Provide an adversarial editor workflow that helps identify continuity, readability, thematic, and human-texture problems.
- Export clean manuscripts suitable for sharing or publishing workflows.

## Non-Functional Priorities

In priority order:

1. Simple UX for non-coders.
2. High-quality AI context management.
3. Reliability and no data loss.
4. Privacy and local-first ownership.

## MVP Scope

### Workspace And Stories

The MVP must support:

- Local workspace creation and opening.
- Multiple stories per workspace.
- One author profile per workspace.
- One style guide per workspace.
- Stories that are mostly independent from each other in MVP.
- Plain local storage using Markdown and JSON files readable outside Bergerac.

Shared story worlds, shared characters across stories, and advanced cross-story continuity are out of scope for MVP.

### Story Artifacts

Each story should support these core artifacts:

- Story premise.
- High-level outline.
- Act outlines.
- Detailed chapter outlines.
- Chapter draft/prose documents.
- Continuity notes.
- Character list and character notes.
- Adversarial editor review reports.

Outlines should be mostly freeform Markdown, edited through a friendly rich Markdown interface rather than a code-like editor.

### Story Structure

Bergerac should support the user's preferred default structure:

```text
Story -> Acts -> Chapters
```

The structure should remain flexible enough to support other fiction workflows later.

When creating a lower-level artifact from a higher-level artifact, such as a high-level outline to an act outline, the user should be able to choose:

- Start blank.
- Copy relevant parent outline text.
- Ask AI to generate a starter document from relevant parent context.

### Editor

The MVP editor should provide:

- Centered writing surface with comfortable prose width.
- Minimal formatting toolbar.
- Document title/header.
- Word count.
- Autosave with debounce after edits.
- Focus/fullscreen mode.
- Split view with outline or context.
- Markdown source toggle.
- Friendly non-coder UI while preserving Markdown as the underlying format.

Milkdown is the preferred Markdown editor candidate because it is Markdown-first and friendlier for prose writers than a code-style editor. Final editor/library choice must pass Apache-2.0 compatibility review.

### Navigation

The left navigation panel should include:

- Story hierarchy and documents.
- Premise, outlines, acts, chapters, character notes, style guide, and related story artifacts.
- Collapsible or unobtrusive behavior.
- Drag/drop reordering of acts and chapters.
- Change indicators for AI-modified files.
- Search/filter for documents.

Document status/progress labels are not required for MVP.

### AI Panel

The right-side AI panel should be temporary-session based for MVP. Persistent chat history is not required.

The AI panel should:

- Be project-aware.
- Use the current document as default context.
- Treat selected editor text as the likely target for user requests.
- Allow direct insertion of useful AI output into the relevant document.
- Route requests to other project artifacts when appropriate, such as updating character notes while a chapter is open.
- Include a per-request model dropdown populated from Pi's available models.

If AI modifies a document other than the active document, it may apply the change directly, but must show notification/change indicators and preserve revert history.

## AI Context Requirements

When working on a chapter or related story artifact, Bergerac should include these by default where relevant:

- Story premise.
- Relevant high-level outline.
- Current act outline.
- Current chapter detailed outline.
- Relevant character notes.
- Style guide.
- Author profile.
- Summaries of previous chapters.
- Continuity notes/facts established so far.

Bergerac should not keep whole previous chapters permanently in context and should not include the whole manuscript by default.

The app should support hybrid retrieval:

- Automatic keyword/search-based retrieval by default.
- User visibility and override of selected context.
- Agents may search previous chapters or notes when needed.
- Semantic/vector retrieval is a stretch goal, not MVP.

## AI Creation And Editing Flows

The MVP should support AI assistance for:

- Premise to high-level outline.
- High-level outline to act outlines.
- Act outline to detailed chapter outlines.
- Detailed chapter outline to draft chapter prose.
- Revising selected prose.
- Continuing from cursor or selection.
- Summarizing completed chapters into continuity notes.
- Extracting/updating project notes where explicitly requested.
- Adversarial editor review.

At every step, users should be able to ask the AI to:

- Generate an initial draft.
- Expand selected text.
- Rewrite selected text.
- Refine or elaborate an outline.
- Generate alternatives.
- Insert changes directly into the relevant document.

## AI Change History And Revert

AI-generated content should be low-friction by default: the AI may directly insert generated outlines, characters, notes, and prose.

To preserve user control, MVP must provide:

- Clear indicators of AI-created or AI-modified content/files.
- Recent AI change history.
- Before/after diffs or snapshots.
- Ability to revert an entire AI request.
- Tracking for AI-created/modified characters, outlines, notes, and prose.

Full Git-backed history is not required for MVP, but Git-style change indicators are a useful model. Git integration remains TBD.

## Characters

The MVP should include first-class character management:

- Simple character list.
- One Markdown notes document per character.
- Character role marking, including major, minor, and POV characters.
- Relationship tracking between characters.
- AI-guided character interview to create or refine any character.
- AI-generated character population from prompts.

Example use case:

```text
Generate 10-20 students at a Midwestern State University. Most should have regional names and backgrounds, and 2-3 should be international students.
```

AI-generated characters may be added directly to the character list, but should be marked as AI-generated.

Stretch goals:

- Separate character continuity facts from general notes.
- Extract character information automatically from prose.
- Tag characters as appearing in specific acts or chapters.
- Attach images or reference material.

## Author Profile And Style Guide

The MVP should include:

- One workspace-level author profile.
- One workspace-level style guide.
- Both stored as freeform Markdown documents.
- AI-guided interviews to create them.
- AI generation or updates from sample prose.

## Safe Edit Blocks

Safe Edit Blocks are an MVP requirement.

They protect sensitive or model-risky passages, such as spicy content, from accidental AI edits. They are especially important because some models may not tolerate certain content well.

Requirements:

- Users can create Safe Edit Blocks through a friendly UI.
- Underlying storage should use Markdown comments for portability.
- Blocks may include an optional reason/label.
- Agents can see protected text by default.
- Agents cannot modify protected text unless the user explicitly directs them to.
- Editors and agents may make suggestions about protected blocks.
- If an agent attempts a forbidden edit, Bergerac should convert it into a suggestion/comment rather than applying the change.

Conceptual Markdown representation:

```markdown
<!-- bergerac:safe-edit-start reason="optional label" -->
Protected passage here.
<!-- bergerac:safe-edit-end -->
```

## Comments And Suggestions

The MVP should show comments/suggestions as:

- Inline markers in the editor.
- A side-panel list linked to document locations.

Storage may be sidecar JSON or a local database/index. It does not need to live inside the Markdown body, but comments and suggestions must persist, survive app restart, and remain linked to document locations.

## Adversarial Editor

The adversarial editor is an important MVP feature.

It is designed to help identify issues in:

- Continuity.
- Human texture.
- Readability.
- Repeated themes, phrases, images, or emotional beats.
- Style guide drift.

MVP requirements:

- Users can create custom editor agents.
- Each editor agent has at least a name, selected model, and instructions/rubric.
- Stock/built-in editor presets may come later.
- Different editor agents can use different models through Pi.
- Default review target is one chapter at a time.
- User may choose multiple chapters or the whole story.
- Multi-chapter or whole-story reviews may spawn multiple subagents in parallel.
- Results are persisted as a review report per run.
- Results also create linked comments/suggestions in the manuscript.
- Suggested changes remain reviewable and revertible.
- Safe Edit Blocks must be respected.

A future reconciliation agent may synthesize multiple editor reports into proposed patches, but this is not required for MVP.

## Export

MVP export should produce clean manuscripts only.

Clean export means:

- Strip app comments.
- Strip suggestions.
- Strip Safe Edit Block markers.
- Exclude internal metadata.

Required MVP export formats:

- DOCX.
- PDF.
- EPUB.

Markdown files remain accessible on disk as the local source format, but clean export should target the formats above.

## Onboarding

The MVP onboarding flow should be:

1. Create or open a local workspace.
2. Configure AI providers/models through Pi.
3. Set up author profile.
4. Set up style guide, optional but recommended.
5. Create story title/basic metadata.
6. Optional guided premise interview.

There should also be an option to skip setup and start blank.

Importing existing manuscripts is not required for MVP.

## Platform And Technical Constraints

MVP target platforms:

- macOS.
- Windows.
- Linux.

Development is expected primarily on macOS and Windows/WSL.

Desktop framework is not final. Electron is the initial inclination, but the decision should be based on:

- Milkdown/editor compatibility.
- Pi integration.
- Packaging quality across platforms.
- Development speed.

Firm technical requirements:

- Local-first storage.
- Plain Markdown and JSON files for user-owned content.
- Pi integration for providers, models, and agent execution.
- Apache-2.0 project licensing.
- Dependencies must be compatible with Apache-2.0/open-source distribution.

## Out Of Scope For MVP

- Timeline and story arc visualizations.
- Importing existing manuscripts.
- Semantic/vector retrieval.
- Full Git/version-control integration.
- Shared story worlds or shared characters across stories.
- Stock adversarial editor presets.
- Character image/reference attachments.
- Persisted AI chat history.
- Advanced project-management features.

## Success Criteria

The MVP is successful when:

- A non-technical writer can create a workspace, configure AI, and start a story without reading documentation.
- A user can move through the full funnel: premise to high-level outline to act outline to chapter outline to draft prose.
- AI reliably uses relevant context bundles instead of dumping the whole manuscript into context.
- Users can generate, expand, revise, and revert AI changes without fear of losing work.
- The adversarial editor can review a chapter and produce useful persisted feedback.
- Users can export a clean manuscript to DOCX, PDF, and EPUB.

## Open Questions

- Which desktop framework should be used for the first implementation?
- Which export libraries best support clean DOCX, PDF, and EPUB generation under Apache-2.0-compatible licensing?
- Should comments/suggestions be stored in sidecar JSON files or a local database/index?
- What exact file/folder layout should be used for multiple stories per workspace?
- How should AI context bundles be previewed and overridden in the UI?
- What is the minimum viable Pi integration surface for provider/model setup and agent execution?
