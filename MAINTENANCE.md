# Maintenance plan

> [!NOTE]
> These outputs are DataCite contributions developed within the PID4NFDI project and are maintained by TIB. The linked data namespace tracks the current DataCite Metadata Schema version (4.7) and is openly licensed (CC BY 4.0).
>
> It is not a normative part of the DataCite Metadata Schema, and the DataCite Metadata Working Group has no plans to formally integrate it.

This plan covers the DataCite linked-data vocabulary published at `https://w3id.org/tib/datacite/` and the toolkit that builds it. It says who looks after it, what routine work keeps it current, how releases are approved, and what happens if a maintainer leaves or the vocabulary is retired.

The technical steps (detect, review, apply, build, publish) are already in the README. This file does not repeat them; it links to them and adds who does what and when.

## 1. What is maintained

| Asset | Where it lives | Owner of changes |
|---|---|---|
| Vocabulary sources, converters, mappings, shapes, JSON Schema | [`selgebali/datacite-metadata-toolkit`](https://github.com/selgebali/datacite-metadata-toolkit) | Lead maintainer |
| Reviewed toolkit (integration copy) | [`TIBHannover/datacite-metadata-toolkit`](https://github.com/TIBHannover/datacite-metadata-toolkit) | TIB co-maintainers |
| Published namespace files (GitHub Pages) | [`TIBHannover/datacite`](https://github.com/TIBHannover/datacite) | TIB co-maintainers |
| Persistent redirects for `w3id.org/tib/datacite/` | [`perma-id/w3id.org`](https://github.com/perma-id/w3id.org), `ids/tib/datacite/.htaccess` | Maintainers listed in that directory, with the TIB administrator of the `/tib/` w3id space |
| Promise of stable IRIs and frozen releases | README, [Versioning model](README.md#versioning-model) | All maintainers |

Changes move through these repositories in the order described in [Source and publication flow](README.md#source-and-publication-flow).

## 2. Roles

Current people are listed in [MAINTAINERS.md](MAINTAINERS.md).

- **Lead maintainer.** Owns the toolkit sources, runs the release pipeline, reviews contributions and keeps this plan current.
- **TIB co-maintainers.** Review and merge in the two TIB repositories, check that published files match the approved bundle, and are listed as contacts on the w3id record. At least one of them must hold admin or maintain rights on both TIB repositories.
- **w3id space administrator (TIB).** Administers the `/tib/` w3id space. Is consulted when the `ids/tib/datacite` redirect directory changes hands or is retired, but is not a vocabulary maintainer.

**Two-person rule.** A release that changes published files needs approval from one maintainer other than its author.

## 3. Routine maintenance

| Task | How often | Who | How |
|---|---|---|---|
| Check for a new DataCite schema release | Quarterly, automatically (2 January, April, July and October) | Workflow, then lead | **Detect DataCite Release** runs on a schedule. If DataCite has published a newer release, the run fails on purpose and the plan is attached to it. GitHub emails scheduled-run failures only to the person who last changed the schedule, so whoever owns this check should make that last change. A maintainer can also run it by hand (see [Step 1 — Detect](README.md#step-1--detect)). GitHub pauses scheduled workflows after 60 days without repository activity, so check that the workflow is still enabled at each annual review. |
| Adopt a new DataCite release | Start within 4 weeks of DataCite's release; publish within 12 weeks | Lead, reviewed by a co-maintainer | Detect → review → apply, then the [release checklist](README.md#release-acceptance-checklist) and [Verify publication](README.md#verify-publication). |
| Check that published IRIs still resolve | Quarterly, and after every publication | Co-maintainers | Spot-check a class, a property, a vocabulary term, the current context, the current manifest, a mapping file, the shapes and the JSON Schema through `w3id.org`, with and without `Accept: text/turtle`. Compare with `CHECKSUMS.sha256` in the publication repository. |
| Triage issues and discussions | As issues arrive | Lead and co-maintainers | Label, answer, and close an issue once it is answered or fixed. Point reporters to the issue templates. |
| Keep CI and dependencies working | Once a year | Lead | Run the full check set in [Checks before a pull request](README.md#checks-before-a-pull-request). Update pinned GitHub Actions and Python/Node dependencies; never rebuild frozen releases to make a check pass. |
| Review this plan, MAINTAINERS.md and the w3id contact list | Once a year | Lead and co-maintainers | Confirm the people and commitments are still accurate. Update `ids/tib/datacite/README.md` in perma-id/w3id.org if contacts changed. |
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

## 5. Redirects on w3id

- The redirect rules live in `perma-id/w3id.org` under `ids/tib/datacite/`. Any change goes through a pull request there; the w3id maintainers merge it.
- The `ids/tib/datacite/README.md` on w3id should list **at least two** contacts, one of them at TIB. Keep it in line with [MAINTAINERS.md](MAINTAINERS.md).
- When a redirect change is merged, test the affected routes and update the README release status the same week.

## 6. Continuity and handover

The vocabulary should keep resolving even if nobody is actively developing it.

**Access inventory.** Keep the table below current. Nobody should be the only person who can merge in any repository that serves the namespace.

| Access | Who |
|---|---|
| Admin on `selgebali/datacite-metadata-toolkit` | Sara El-Gebali |
| Admin on `TIBHannover/datacite-metadata-toolkit` | Sara El-Gebali, Stephanie Hagemann, Torsten Kahlert |
| Admin on `TIBHannover/datacite` | Sara El-Gebali, Stephanie Hagemann, Torsten Kahlert |
| Listed contacts in w3id `ids/tib/datacite/README.md` | Sara El-Gebali, Torsten Kahlert, Stephanie Hagemann, Roman Baum |

**If a maintainer steps down,** before leaving they:

1. Name a successor or confirm that the remaining maintainer takes over, and update MAINTAINERS.md, CODEOWNERS and the w3id contact list.
2. Transfer or grant repository access so the inventory above has no gaps.
3. Finish or hand over any open release, and write down its state in the release PR.
4. Close or reassign their open issues.

**If the source repository can no longer be maintained under a personal account,** transfer `selgebali/datacite-metadata-toolkit` to the TIBHannover organisation, or make `TIBHannover/datacite-metadata-toolkit` the source repository, and update the [Source and publication flow](README.md#source-and-publication-flow).

## 7. End of life

If the vocabulary stops being developed (for example because DataCite publishes an official RDF vocabulary that replaces it):

1. Freeze the current release: no further term or model changes.
2. Put agreements in place with DataCite, and with the TIB w3id space administrator, on how the `w3id.org/tib/datacite/` IRIs map to the official DataCite vocabulary.
3. Once agreed, change the w3id redirect rules (a pull request to `ids/tib/datacite/` in perma-id/w3id.org) so the IRIs point to the official DataCite equivalents. IRIs without a clear equivalent keep resolving to the archived files.
4. Keep `TIBHannover/datacite` published until the new redirects are live, so the IRIs never stop resolving during the switch.
5. Add a notice to the namespace index page and README pointing to the official DataCite vocabulary.
6. Archive the toolkit repositories (read-only) rather than deleting them.
