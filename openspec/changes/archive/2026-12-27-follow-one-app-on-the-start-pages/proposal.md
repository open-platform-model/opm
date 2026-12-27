## Why

"Start here" shows five diagrams in a row with almost no text, and "What OPM is" explains nearly everything at once in about 2,500 words. A newcomer who knows Kubernetes, but not OPM or CUE, gets names before they get a picture of what happens.

## What Changes

- `docs/site/start/_index.md`: follows one small app, `web_app` deployed as `shop`, in four steps, with two diagrams. The release status becomes three sentences.
- `docs/site/start/what-is-opm.md`: explains the same app in less than 1,200 words, begins with the one idea of CUE that a reader needs, and moves before the Quickstart in the menu. Its address stays.
- `docs/site/start/vision.md`: the lines around the diagram say that the backup half is an example.
- `docs/site/start/opm-for-kubernetes-users.md`: the row "Owner" says that nothing refuses a change made with kubectl.
- `docs/site/start/opm-for-kubernetes-users.md` and `docs/site/reference/glossary.md`: two old statements that the new Concepts pages contradict are corrected (a misspelled value in an instance package is refused; `init` writes `package instance`). Their examples name catalog 5, and the row "Colliding contract" says that one platform can hold the majors 4 and 5 of the opm catalog.
- `docs/STYLE.md`: the rules that keep the start pages this way.
- `.opm-docs-version` and the docs-kit references in `.github/workflows/`: v0.15.0, the first release that knows the diagram `rule-and-value`.

## User stories

- As a Kubernetes user new to OPM, I want to follow one app from its description to the cluster, so that I know what I would write and what I would get.
- As a reader of the Quickstart, I want to have met `int & >=1 | *1` before, so that the first real file is no riddle.
- As somebody who evaluates OPM, I want to see in a few sentences whether it is stable.

## Impact

Readers of the public site, in version 1.6 of the site and later. The owner decided that the versions 1.0 to 1.5, which take the 1.0 line of this repo, keep the old pages. The commit type is `docs`, which releases a patch in the 1.1 line. It must not be `feat`: that would open the line 1.2, which no site version takes yet.

Details that leave "What OPM is" stand on the Concepts pages in `core` and on "OPM for Kubernetes users". The site must run docs-kit v0.15.0 and draw the new diagrams before this merges. The released edition of `core` must also hold the written Concepts pages, or the links and the moved details lead to empty pages.

## Enhancement

None.
