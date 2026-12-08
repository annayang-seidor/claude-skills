---
name: engineering-writing
description: How to write the text around code - code comments and Javadoc, ADRs, PR descriptions, PR and review comments, and commit messages. Use whenever writing or editing any of these, e.g. "add a comment", "write an ADR", "supersede the ADR", "update the PR description", "reply on the PR", "write the commit message".
---

# Engineering writing

Short, plain text that says only what the code, diff or ticket doesn't. One shared rule set, then one section per kind of text.

## Shared rules

- English, plain language, short sentences. Lead with the point.
- Leave out what an intermediate developer can see in the code, the diff, the ticket or a linked doc.
- No HTML tags anywhere (`<p>`, `<ul>`, `<li>`, `<b>`, `<details>`, `<br>`).
- Markdown: one line per paragraph, list item or table row. Never hard-wrap prose at a fixed width.
- No secrets, tokens, customer data or real credential values. Use key names or placeholders like `${my.api.client.secret}`.
- Repo instructions win over this skill, e.g. a CLAUDE.md that forbids AI attribution in commits or PRs.
- When editing existing text, shorten it instead of adding more on top, and keep it in step with the code: remove what is no longer true.

## Code comments and Javadoc

- Default: no comment. Write one only for a reason the code can't show: why POST isn't retried, why a check needs two conditions, a spec or vendor quirk, a security rule.
- One or two plain sentences. `{@link}` / `{@code}` only where they really help.
- Don't restate the class or method name, the parameters, or an obvious return value.
- The same rules apply to comments added while fixing code review findings: one short line, not the review's reasoning.

Bad:

```java
/**
 * Base class of the carrier REST clients. Structure follows AbstractApiClient.
 * <ul>
 * <li>Configuration check before any token or HTTP call.</li>
 * <li>Every call sends {@code Authorization: Bearer <token>}, {@code client_id} and {@code client_secret}.</li>
 * <li>401/403: invalidate the token that was sent, get a new one and retry once ...</li>
 * ...
 * </ul>
 */
```

Good:

```java
/**
 * Base class of the carrier REST clients (ADR-001). Every call sends the bearer token and the API key.
 *
 * A 401/403 is retried once with a new token, also for POST: the carrier rejected the request without processing it.
 * Transport errors are retried once for GET only, never for POST, to avoid duplicate shipments or pickups.
 */
```

## ADRs

- Never rewrite an accepted ADR. Keep its text and append ` (superseded by ADR-NNN)` to the end of each line a later decision replaces. In a table row, put it inside the last cell, before the closing `|`, so the table still renders.
- Put the new decisions in a new ADR. Then point any docs or code comments that referenced the replaced lines to the new ADR, and add it to the project's ADR index.
- Explain the reason and the concept, not the implementation: no class names, method signatures or line-level detail unless the decision is about them.
- A proposed (not yet accepted) ADR may still be edited in place.

Template:

```markdown
---
status: proposed
date: YYYY-MM-DD
deciders: <team / roles>
consulted: <people or none>
ticket: <ticket key>
supersedes: <ADR-NNN lines, or none>
---

# ADR-NNN: <title>

## Context and Problem Statement
<2-4 sentences: what forced a decision.>

## Decision Drivers
- <driver>

## Decisions

### 1. <decision in a few words>
<What we do, in 1-3 sentences.>

**Why:** <the reason.>

**Rejected:** <alternative, and why not.>

**Trade-off:** <only if there is one.>

## Consequences
- <what people must do or know now>

## Confirmation
- <how we know it holds: tests, checks, a manual step>
```

## PR descriptions

Template:

```markdown
## <TICKET>: <title>

<One line: what this adds.> **No callers change** / <what does not change>.

### How it works
<Mermaid diagram when there is a flow, then at most 3-4 short bullets for rules the diagram can't show.>

### Config keys
- Added to committed files: <names, or none>.
- Optional, with code defaults: <name (default)>.
- Needed before use (secret properties, names only): <names>.

### Docs
- <ADRs or docs added or changed, one line each.>

### Testing
- <one line per check, with the result; say how tests were run if not the standard runner.>

### For review
- <decisions the reviewer must confirm: new bean ids, ADR status, schema changes.>
```

- Use a Mermaid `flowchart TD` for request flows, retry rules and decision trees. Keep node and edge labels plain words: no brackets, parentheses or quotes inside them.
- Update the description after every push that changes behaviour, config or docs. Rewrite the affected part; don't append a changelog.

Example diagram:

```mermaid
flowchart TD
    A[API client call] --> B{Config keys set?}
    B -- no --> X1[NOT_CONFIGURED]
    B -- yes --> C[Get token: cached, or one POST]
    C --> D[Call the API]
    D -- 2xx --> OK[Response]
    D -- 401 or 403 --> E{First retry?}
    E -- yes --> F[Invalidate token] --> C
    E -- no --> X2[API_ERROR]
```

## PR and review comments

- Lead with the point in the first sentence.
- To compare two approaches, use a table: topic, theirs, ours, why. One short phrase per cell.
- For review findings, give: the problem, a concrete failure scenario, the fix, and whether it is our code or behaviour dictated by a spec or mock. If a spec dictates it, explain that in the reply rather than changing the code.
- Link to the PR description or an ADR instead of repeating them.

## Commit messages

- Subject: `<prefix> - <what changed>` when the repo uses a prefix (e.g. `PROJ-123 - Merge client exceptions into one type`); otherwise follow the repo's recent `git log` style.
- Body: a few lines on why, plus config keys added or removed and anything the reviewer or deployer must do (e.g. "run this migration on staging").
- No AI attribution where the repo forbids it.
