# Laravel-Inspired Documentation Style

Use this reference to mirror the observable strengths of Laravel documentation without copying Laravel-specific phrasing or product assumptions.

## Tone
- Sound calm, certain, and practical.
- Prefer "do this" over "you may want to consider doing this."
- Avoid hype, marketing adjectives, and inflated claims.
- Write like a steady guide, not a sales page or blog post.

## Openings
- Start most pages with a short orientation paragraph.
- In one compact opening, answer:
  - what this page covers
  - who it is for
  - what the reader can do after reading it

Good:

```md
Rate limits help you control how often clients can call your API. This guide shows you how to define limits, attach them to routes, and return clear responses when clients exceed them.
```

Weak:

```md
This section discusses rate limiting in detail and explores several concepts you should understand before implementing your own solution.
```

## Headings and Section Depth
- Use headings that describe the purpose of the section, not vague labels.
- Prefer a clean hierarchy with shallow depth.
- Only add another subsection when it helps scanning or isolates a real topic.

Good headings:
- `## Configure the Client`
- `## Defining Custom Limits`
- `## Handling Validation Errors`

Weak headings:
- `## Overview`
- `## More Information`
- `## Advanced Topics`

## Paragraph Length
- Keep paragraphs short and single-purpose.
- Prefer one to three concise paragraphs per section.
- Split when the topic changes from explanation to action, or from default path to caveat.

## Example Placement
- Put examples immediately after the statement they clarify.
- Keep examples short enough to scan.
- Prefer one strong example over multiple repetitive variants.
- Use examples to remove ambiguity, not to prove exhaustiveness.

Good:

~~~md
Use the `--force` flag only in non-interactive environments:

```bash
deploy --force
```
~~~

Weak:

```md
Below are several examples of the command in many contexts even though the core behavior does not change.
```

## Commands and Code Blocks
- Present commands in the order the reader should run them.
- Keep setup commands together.
- Add a short line before a code block when the intent is not obvious.
- Do not narrate every line if the command is already self-explanatory.

## Cross-Linking
- Link when the reader likely needs deeper explanation or a follow-up task.
- Do not interrupt a paragraph with unnecessary links.
- Prefer linking from short phrases that naturally name the destination topic.

Good:
- `For more information, see the authentication guide.`
- `You may customize this behavior in the queue configuration docs.`

Weak:
- Linking every framework term in a paragraph.
- Adding "click here" style links.

## Notes and Warnings
- Use notes and warnings sparingly.
- Reserve warnings for behavior that can cause incorrect output, security problems, data loss, or confusion.
- Reserve notes for short context that helps the reader make a decision.

Good warning triggers:
- breaking changes
- destructive commands
- environment-specific pitfalls
- security-sensitive steps

Poor warning triggers:
- minor preferences
- trivia
- details that belong in normal prose

## Laravel-Like Rhythm
- Introduce the topic briefly.
- Show the default path.
- Expand with the next most likely customization.
- End with related reference or next-step material only if it helps completion.

## Avoid
- long scene-setting introductions
- feature marketing language
- giant paragraphs
- redundant examples
- deeply nested bullet trees
- unexplained jargon
- references to "best practices" without saying what to do
