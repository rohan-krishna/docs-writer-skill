---
name: docs-writer
description: Write, rewrite, and edit technical or product documentation with a clear Laravel-inspired style. Use when Codex needs to create or improve README files, getting started guides, installation docs, onboarding docs, API references, concept pages, task guides, upgrade notes, or any documentation that should be calm, practical, well-structured, and easy to scan.
---

# Docs Writer

Write concise, reader-first documentation that explains the right amount at the right time. Prefer Laravel's documentation qualities: short orientation paragraphs, strong sectioning, practical examples, confident tone, and progressive disclosure.

## Workflow
1. Identify the document type, target reader, and the outcome they need.
2. Choose the page shape before drafting:
   - installation or getting started
   - task guide or how-to
   - concept or explanation
   - API or reference
   - upgrade or migration notes
3. Open with the shortest complete orientation paragraph. Tell the reader what this page covers, what they will finish with, and any prerequisite knowledge that matters.
4. Explain the default path first. Put the happy path before options, exceptions, or advanced edge cases.
5. Add examples only when they remove ambiguity or help the reader verify success.
6. End with an editing pass for flow, factual accuracy, scannability, and consistency.

## Writing Rules
- Prefer calm, direct prose over promotional or clever language.
- Use declarative headings that tell the reader what the section does.
- Keep paragraphs short. Most sections should move after one to three short paragraphs.
- Explain concepts before caveats. Add edge cases only after the main path is clear.
- Prefer concrete commands, payloads, or examples over abstract explanation.
- Avoid jargon when a plain term works. If jargon is necessary, define it quickly.
- Use bullets for options, differences, requirements, and checklists. Use prose for explanation.
- Use notes or warnings sparingly. Add them only when they prevent a mistake, data loss, security issue, or surprising behavior.
- Keep examples realistic and minimal. Do not pad the page with redundant samples.
- Cross-link only when the target page genuinely helps the reader go deeper or complete the next step.

## Document Patterns
### Installation or Getting Started
- Start with what the reader will install or set up.
- List prerequisites before commands.
- Present commands in execution order.
- State the expected success outcome after the setup steps.

### Task Guide or How-To
- Start with the task outcome.
- Keep the steps linear and action-focused.
- Explain only the decisions required to finish the task safely.

### Concept or Explanation
- Start with the main idea in plain language.
- Build from default behavior to mental model to nuance.
- Use one concrete example to anchor the explanation.

### API or Reference
- Start with what the interface does.
- Document required inputs before optional ones.
- Show a compact example request or response when it clarifies the contract.
- Keep reference sections predictable: purpose, parameters, behavior, returns, errors, examples.

### Upgrade or Migration Notes
- State who should read the page.
- List breaking changes first.
- Pair each change with the action required to adapt.
- Call out anything that can cause silent breakage, data issues, or behavioral drift.

## Editing Checklist
- Confirm the page solves one clear reader problem.
- Remove throat-clearing and repeated explanations.
- Verify prerequisites, commands, paths, versions, and names.
- Check that headings form a clean outline without filler sections.
- Ensure examples clarify behavior instead of restating it.
- Tighten transitions so each section naturally leads to the next one.
- Replace vague claims with concrete guidance.
- Keep terminology, capitalization, and voice consistent across the page.

## References
- Read [references/laravel-style.md](references/laravel-style.md) when you need concrete Laravel-like style guidance, section rhythm, and example placement rules.
- Read [references/documentation-patterns.md](references/documentation-patterns.md) when you need outlines or rewrite patterns for a specific doc type.
