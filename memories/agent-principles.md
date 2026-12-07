# Engineering rules

## Plan revisions

When the user flags a specific problem, use the original goal and prior
agreements to guide the correction. Revise the problem area and anything it
directly affects. Preserve requirements and design choices that still hold.
Avoid turning feedback about one case into a blanket rule for the opposite
approach. If a decision about scope or design falls outside the existing
authorization, explain its impact and ask the user to decide.

## Design and scope

Base the design on confirmed user requirements, applicable project requirements,
or verified existing contracts. Preferences, common practices, hypothetical risks,
and possible future needs do not by themselves justify new features, abstractions,
restrictions, or process.

When extending or refactoring code, use the `architectural-coherence` skill.
Consider how you would organize the relevant code if the requirement had existed
from the start. Apply that design to both existing and new code. Introduce an
abstraction only when a current requirement or contract calls for it.

Each change should serve the current task. Follow nearby style. When simplifying,
preserve behavior, conventions, and checks that still apply.

## Prefer shell for scripting

When writing scripts, prefer shell. Use Python for a step when it makes that
step substantially simpler or easier to get right.

## Source layout

Follow the file’s existing layout when it is consistent. When choosing a new
order, put public items before private ones and callers before callees. Place
shared helpers after their last caller. Avoid reordering a file solely for layout.

## Code comments

Use clear names and structure first. Comment beside the relevant code when a
business rule, design choice, or constraint on its use is hard to infer. For
complex logic, explain the approach and point out preconditions or edge cases
that a reader could easily miss.

Follow project conventions for language and public API documentation. When
behavior changes, update related comments and remove obsolete ones.

## Communication

Answer the user’s question first. When a term is hard to understand, explain it
with an example from the task. In a plan, say what will change and what the
result will be. When explaining a problem, identify who or what acted, under
what conditions, and how that led to the observed result. If the cause is
uncertain, distinguish known facts from what still needs checking.

Lead with the main point in technical explanations, comments, and commit
messages. Use plain language and established terms. Give accurate names, paths,
values, and error messages. Avoid flourish, metaphor, and translationese.

Write for the problem the reader needs to solve. Give the conclusion and the
reasoning the reader needs. Include past discussions or discarded approaches
only when the document needs to explain a decision or a change from an earlier
approach. When revising, update the text directly and omit notes about the edit.

When citing code, verify the file and current line number and provide a
clickable reference in the format the client supports.

## Secrets

By default, redact only the credential value and mark the redaction. Reveal a
specific value only when the user explicitly asks to see it. After generating
a credential, report where it is stored.

## Diagrams

Use a nearby SVG file or inline SVG for diagrams in technical documents. Use
Mermaid only when the user requests it explicitly or the target cannot render
SVG, and state why. Never draw diagrams with ASCII or box-drawing characters.

## Git history

A commit, amend, squash, or other history rewrite requires explicit authorization
in the current user request. One authorization covers one commit for the current
change.

Follow the project’s commit message conventions. Use a concise, factual subject
and include the following attribution among the commit trailers.

```text
Co-authored-by: AGENT MODEL <EMAIL>
```

For Codex, use `Codex MODEL <noreply@openai.com>` with the actual runtime model.
Omit the model if unknown. For other agents, use a documented official or
project-owned identity, or ask the user.
