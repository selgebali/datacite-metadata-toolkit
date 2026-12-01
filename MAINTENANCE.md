# Maintenance plan

This plan covers the DataCite linked-data vocabulary published at `https://w3id.org/tib/datacite/` and the toolkit that builds it. It says who looks after it, what routine work keeps it current, how releases are approved, and what happens if a maintainer leaves or the vocabulary is retired.

The technical steps (detect, review, apply, build, publish) are already in the README. This file does not repeat them; it links to them and adds who does what and when.

> **Draft status.** Items marked `[TO CONFIRM]` are commitments that have not been agreed yet. Replace each one with the agreed value, or remove the item, before this plan is treated as binding. The list of open decisions is at the end.

## 1. What is maintained

| Asset | Where it lives | Owner of changes |
|---|---|---|
| Vocabulary sources, converters, mappings, shapes, JSON Schema | [`selgebali/datacite-metadata-toolkit`](https://github.com/selgebali/datacite-metadata-toolkit) | Lead maintainer |
| Reviewed toolkit (integration copy) | [`TIBHannover/datacite-metadata-toolkit`](https://github.com/TIBHannover/datacite-metadata-toolkit) | TIB co-maintainer `[TO CONFIRM]` |
| Published namespace files (GitHub Pages) | [`TIBHannover/datacite`](https://github.com/TIBHannover/datacite) | TIB co-maintainer `[TO CONFIRM]` |
| Persistent redirects for `w3id.org/tib/datacite/` | [`perma-id/w3id.org`](https://github.com/perma-id/w3id.org), `tib/datacite/.htaccess` | Maintainers listed in that directory, with the TIB administrator of the `/tib/` w3id space |
| Promise of stable IRIs and frozen releases | README, [Versioning model](README.md#versioning-model) | All maintainers |

Changes move through these repositories in the order described in [Source and publication flow](README.md#source-and-publication-flow).

## 2. Roles

Current people are listed in [MAINTAINERS.md](MAINTAINERS.md).

- **Lead maintainer.** Owns the toolkit sources, runs the release pipeline, reviews contributions and keeps this plan current.
- **TIB co-maintainer** `[TO CONFIRM]`. Reviews and merges in the two TIB repositories, checks that published files match the approved bundle, and is the second contact on the w3id record. Must hold admin or maintain rights on both TIB repositories.
- **w3id space administrator (TIB).** Administers the `/tib/` w3id space. Is consulted when the `tib/datacite` redirect directory changes hands or is retired, but is not a vocabulary maintainer.

**Two-person rule.** Once a co-maintainer is named, a release that changes published files needs approval from one maintainer other than its author. Until then the lead maintainer may self-merge, and the PR must say so.

## 3. Routine maintenance

| Task | How often | Who | How |
|---|---|---|---|
| Check for a new DataCite schema release | `[TO CONFIRM: proposed quarterly]` | Lead | Run **Actions → Detect DataCite Release** with blank inputs (see [Step 1 — Detect](README.md#step-1--detect)). The run's summary says whether a newer release exists. |
| Adopt a new DataCite release | Start within `[TO CONFIRM: proposed 4 weeks]` of DataCite's release; publish within `[TO CONFIRM: proposed 12 weeks]` | Lead, reviewed by co-maintainer | Detect → review → apply, then the [release checklist](README.md#release-acceptance-checklist) and [Verify publication](README.md#verify-publication). |
| Check that published IRIs still resolve | `[TO CONFIRM: proposed quarterly]`, and after every publication | Co-maintainer | Spot-check a class, a property, a vocabulary term, the current context, the current manifest, a mapping file, the shapes and the JSON Schema through `w3id.org`, with and without `Accept: text/turtle`. Compare with `CHECKSUMS.sha256` in the publication repository. |
| Triage issues and discussions | `[TO CONFIRM: proposed first reply within 10 working days]` | Lead and co-maintainer | Label, answer, and close an issue once it is answered or fixed. Point reporters to the issue templates. |
| Keep CI and dependencies working | `[TO CONFIRM: proposed twice a year]` | Lead | Run the full check set in [Checks before a pull request](README.md#checks-before-a-pull-request). Update pinned GitHub Actions and Python/Node dependencies; never rebuild frozen releases to make a check pass. |
| Review this plan, MAINTAINERS.md and the w3id contact list | Once a year, in `[TO CONFIRM: month]` | Lead and co-maintainer | Confirm the people and commitments are still accurate. Update the w3id `README.md` in `tib/datacite/` if contacts changed. |
| Keep the README release status current | After every publication | Whoever published | Update the dated [Release status](README.md#release-status). |

## 4. Releases

The release procedure itself is in the README:

1. [Upgrading to a New DataCite Version](README.md#upgrading-to-a-new-datacite-version) for a new DataCite schema release.
2. [Revisions of one DataCite version](README.md#revisions-of-one-datacite-version) for a modelling revision such as `4.7-r2`.
3. [Protecting frozen releases](README.md#protecting-frozen-releases) before a release replaces the current one.
4. [Release acceptance checklist](README.md#release-acceptance-checklist) and [Verify publication](README.md#verify-publication) before a release is called done.

Additional rules from this plan:

- A canonical term IRI is never removed or reused for a different meaning. A term that DataCite drops is marked deprecated (`owl:deprecated true`, with a `skos:historyNote`) and stays resolvable.
- Frozen versioned distributions are never rebuilt. A correction to one follows the documented frozen-file exception and is recorded in [Version History](README.md#version-history).
- Each release is announced in `[TO CONFIRM: where — for example a GitHub release in TIBHannover/datacite, the PID4NFDI channel, a mailing list]`.

## 5. Redirects on w3id

- The redirect rules live in `perma-id/w3id.org` under `tib/datacite/`. Any change goes through a pull request there; the w3id maintainers merge it.
- The `tib/datacite/README.md` on w3id should list **at least two** contacts, one of them at TIB. Today it lists only the lead maintainer. `[TO CONFIRM: TIB contact to add]`
- When a redirect change is merged, test the affected routes and update the README release status the same week.

## 6. Continuity and handover

The vocabulary should keep resolving even if nobody is actively developing it.

**Access inventory.** Keep the table below current. Nobody should be the only person who can merge in any repository that serves the namespace.

| Access | Lead maintainer | TIB co-maintainer |
|---|---|---|
| Admin on `selgebali/datacite-metadata-toolkit` | yes | `[TO CONFIRM]` |
| Admin or maintain on `TIBHannover/datacite-metadata-toolkit` | `[TO CONFIRM]` | `[TO CONFIRM]` |
| Admin or maintain on `TIBHannover/datacite` | `[TO CONFIRM]` | `[TO CONFIRM]` |
| Listed contact in w3id `tib/datacite/README.md` | yes | `[TO CONFIRM]` |

**If a maintainer steps down,** they give `[TO CONFIRM: proposed 3 months]` notice where possible and, before leaving:

1. Name a successor or confirm that the remaining maintainer takes over, and update MAINTAINERS.md, CODEOWNERS and the w3id contact list.
2. Transfer or grant repository access so the inventory above has no gaps.
3. Finish or hand over any open release, and write down its state in the release PR.
4. Close or reassign their open issues.

**If the source repository can no longer be maintained under a personal account,** transfer `selgebali/datacite-metadata-toolkit` to the TIBHannover organisation, or make `TIBHannover/datacite-metadata-toolkit` the source repository, and update the [Source and publication flow](README.md#source-and-publication-flow). `[TO CONFIRM: whether this transfer should happen now rather than on departure]`

## 7. End of life

If the vocabulary stops being developed (for example because DataCite publishes an official RDF vocabulary that replaces it):

1. Announce the decision and a date, in the same places as releases.
2. Freeze the current release: no further term or model changes.
3. Keep `TIBHannover/datacite` published and the w3id redirects in place for at least `[TO CONFIRM: proposed 10 years, or indefinitely]`. Persistent identifiers must keep resolving after development ends.
4. Add a notice to the namespace index page and README pointing to the successor vocabulary, and add `rdfs:seeAlso` or mapping links to it where a clear equivalent exists.
5. Archive the toolkit repositories (read-only) rather than deleting them.
6. If GitHub Pages hosting must end, move the files to another host and change the w3id redirect target, so the IRIs do not change. Agree this with the TIB w3id space administrator.

## 8. Open decisions

These need an answer before the `[TO CONFIRM]` markers above can be replaced:

1. Who is the TIB co-maintainer, and what GitHub account do they use? (Besides the lead maintainer, the git history has commits from `Deniz` and `rombaum`.)
2. Which release-check cadence and adoption window should be committed to?
3. Should the detect workflow also run on a schedule, and if so, how should it notify maintainers?
4. Where are releases announced?
5. Who holds which access today on the two TIB repositories?
6. Should the source repository move into the TIBHannover organisation now?
7. How long does TIB commit to keeping the namespace resolvable after end of life?
