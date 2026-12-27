## Context

The site draws nine new diagrams that follow one app. The pages were written around the old ones.

## Goals / Non-Goals

**Goals:**

- The start pages, the diagrams and the menu tell one story in one order.
- No fact is lost: each one that leaves "What OPM is" has another page.

**Non-Goals:**

- The Quickstart, and "What OPM does not do" do not change. The glossary changes only where it contradicts the new Concepts pages.

## Decisions

- **"What OPM is" comes before the Quickstart.** It is short enough to come first, and it explains the rule that the Quickstart shows. Keeping the Quickstart first would tell the story in another order than the diagrams.
- **The comparison with Kubernetes comes after the explanation.** The page says what OPM does, and then what it is like. Helm gets one paragraph there, because the page no longer expects that the reader has used it.
- **"What enforces this" lists only rules that the page states.** The others stand on the Concepts pages.
- **Links to the Concepts pages name the page, not a heading,** except "Three ways an instance reaches a cluster" on "Modules and instances".

## Libraries

Settled at architecture design. No library is added. docs-kit, the tool that builds the docs bundle, moves from v0.13.0 to v0.15.0 in `.opm-docs-version` and in each `publish.yml` reference in `.github/workflows/`, because 0.15.0 is the first release that knows the diagram `rule-and-value`.

## Risks / Trade-offs

- [The page grows back] -> `docs/STYLE.md` holds the limit and says where details go.
- [A page calls a diagram that the published site does not know] -> The merge waits for the site.

## Durable decisions

- The start pages follow one app, "What OPM is" has at most 1,200 words, and details stand on the Concepts pages: `docs/STYLE.md`.
