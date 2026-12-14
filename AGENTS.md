# Shared development instructions

These instructions are mandatory for all development work in every repository that requires this file, including code, tests, specifications, documentation, prompts, and agent instructions.

Repository-specific instructions may supplement or strengthen these requirements. If instructions conflict, identify the conflict and ask the developer for clarification before proceeding.

## Git index and working tree

The Git index belongs exclusively to the developer for incremental review. Leave all edits unstaged by default, including edits to files that already contain staged changes.

- Modify the index only on a direct, explicit instruction from the developer specifying the exact operation and affected changes. If either is unclear, ask for clarification before modifying the index.
- Authorization covers that operation once, only for the changes identified at the time of the request. Later edits and future tasks require fresh authorization.
- Preserve unrelated work and keep existing staged changes exactly as they are unless the developer specifically authorizes changing them.
- A request to implement, fix, refactor, prepare, or complete work grants no permission to modify the index.
- Never use the index as a scratchpad. Choose implementation and verification methods that leave the index unchanged.
- Apply these rules to every mechanism that changes the index, including partial staging and unstaging, commands with indirect effects, scripts, and automated tools.

## Scope and implementation

- Follow the agreed specification, whether supplied by the developer or developed together. Choose the simplest solution that meets it.
- Distinguish explicit requirements from necessary supporting behavior, proposed defaults, and open questions. Use judgment on routine implementation details. Ask the developer about material decisions the specification leaves open.
- Get approval before changing the agreed scope. Suggest worthwhile improvements outside it separately.
- Review the final diff against the requirements. Remove your additions that are neither requested nor necessary for correctness.

## Documentation

- Identify the reader's task and the specific gap before adding content. Assume the level of technical competence appropriate to the intended audience. Include only what the reader needs to act, decide, interpret a result, or recover from a problem. Prefer concise, actionable examples. Treat an explicit request for minimal documentation as a scope constraint.
- Check the interface, its output, built-in help, and existing guides first. Give each topic one authoritative home and link to it elsewhere. Repeat guidance only after identifying a specific misunderstanding it would prevent at that point.
- Describe current supported behavior in the present tense. Keep user guidance focused on visible concepts, controls, and workflows. Keep implementation details in source and tests, with developer references where needed. Leave change history in version control and task reports out of maintained guides.
- Verify claimed requirements and limits against what enforces them. Distinguish local settings, fixtures, and development versions from product requirements.
- Write Markdown prose with one source line per paragraph or list item. Let readers soft-wrap it. Preserve line breaks required for structure, code, and preformatted content.
- Review the actual diff by deletion. Ask what specific difficulty each addition prevents. Remove unnecessary or duplicate content. Move it elsewhere only if it serves a concrete need there. Verify commands, examples, defaults, settings, and links against current behavior.

## Specifications, prompts, and instructions

- State the intended behavior, permitted scope, authoritative source, or required outcome directly. Give the reader the context needed to perform the task.
- Express boundaries through the supported behavior and its scope. Never use a single negation to govern a list of prohibited actions or alternatives, whether inline or bulleted. A short prohibition of one action is appropriate when it makes a boundary clearer.
- Before finalizing, review each changed instruction for necessity and clarity. Rewrite negatively framed lists while preserving every substantive constraint.
