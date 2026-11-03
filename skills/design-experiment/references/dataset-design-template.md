# Dataset Design Template

Copy this into `docs/design/dataset/<slug>.md` and fill every section. Parallel in
shape to the experiment-design template — same skeleton, dataset-specific
prompts. A section you can't fill is a design gap; close it before building.

---

## Template (copy below this line)

```markdown
---
type: Dataset Design
title: <one-line title>
description: >
  <one-line purpose>
tags: [dataset, <structure>, <domain>]
timestamp: <YYYY-MM-DD>
status: Draft   # Draft | Approved | Built | Validated | Released
slug: <kebab-case-slug>
# This document follows the Open Knowledge Format (OKF):
#   https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md
# `resource` is intentionally omitted — a design doc is an abstract specification,
#   not a physical resource (even after the dataset is built). Artifact linkage
#   lives in tacit-knowledge.md + the "Status & links" section below.
---

# Dataset Design: <one-line title>

## Purpose

What this dataset is *for*, in one sentence. The downstream use that
justifies building it.

## Requirements

- **Source data:** which catalog table(s) / existing dataset(s) members come
  from.
- **Target size & composition:** how many members, class balance, any
  inclusion/exclusion filters.
- **Element types:** which tables contribute members
  (`deriva_ml_list_dataset_element_types`); register missing ones first.
- **Balance constraints:** per-class minimums, stratification column, etc.

## Ingest plan

*(Fill this ONLY when the source data is raw files on disk that must be ingested
into the catalog. If the members already exist in the catalog, skip this section
— go straight to Structure plan.)*

Specify how the raw files become catalog assets. The pipeline mechanics are owned
by `/deriva-ml:setup-ml-catalog` (the phased `register → upload` loader); this
section is the *spec* the loader config implements:

- **Source location & layout:** where the files are (path/URL) and the directory
  shape — flat, or partitioned (e.g. `train/`, `test/`). This sets the loader's
  `SOURCE_ROOT` + `PARTITIONS`.
- **Asset table & types:** which hosted asset table the bytes land in (e.g.
  `Image`) and the `Asset_Type` tag(s) — created in the loader's schema phase.
- **File (source) Dataset_Type:** the `Dataset_Type` for the by-reference File
  dataset the *register* phase creates (default `Source`; or the built-in `File`).
  Note any new vocabulary terms the loader must seed.
- **Phasing:** register (add_files → by-reference File dataset) → upload (bytes →
  Hatrac assets) → features (per-row labels, if any). Note what each execution
  produces.
- **Handoff:** after upload, organizing the hosted assets into the dataset(s)
  described in *Structure plan* below is `/deriva-ml:dataset-lifecycle`'s job.

## Structure plan

- **Pattern:** standalone / split (train/test/val) / subsample / curated
  subset / manual nesting.

### Datasets produced

**Enumerate every dataset this design creates** — a single design often yields
several (e.g. a Complete dataset plus Training/Testing partitions, or a
subsample). One entry per dataset; fill all four columns:

| Dataset (name / slug) | Dataset_Type tags (Role / Content / Origin) | Description | Members — what's in it |
|---|---|---|---|
| `<name>` | Role `<…>`, Content `<…>`, Origin `<…>` | one line: what this dataset is for | which element types + how many, the selection/filter that defines membership, and (for partitions) how it relates to its siblings |
| … | … | … | … |

Notes on the columns:
- **Dataset_Type tags (three axes):** Role (Training/Testing/Complete/…), Content
  (Labeled/…/domain tags), Origin (Split/Split_Partition/Subsample — auto-applied
  by the producing operation). State the tags each output will carry.
- **Description** is the human-readable `description` the dataset row gets at
  creation — write it here so the build uses it verbatim (no empty/placeholder
  descriptions). See `/deriva-ml:generate-descriptions` for the quality bar.
  For a source dataset, put the card's one-sentence summary here and the rest
  in *Dataset card* below.
- **Members** is the substantive part: for each dataset say *what* its members are
  (which element type(s), the count or count-rule, the inclusion/exclusion filter
  that defines the set) and, for a split/subsample, how membership partitions
  relative to the parent and sibling datasets (disjoint? stratified on what?).

## Dataset card

*(Fill this ONLY when the design produces a source dataset: one holding collected
data, not a split, subsample or curated subset of another dataset. Derived
datasets point to their source's card instead.)*

Draft the card sections the source dataset's description will carry, so the
build uses them verbatim. The card's template, rules and a worked example are
owned by `/deriva-ml:generate-descriptions`:

- **Intended use** and what the data is **not for**.
- **Collection:** who acquired it, how, where, over what period, and the
  inclusion and exclusion criteria.
- **Labels:** who labeled, under what instructions, and how disagreements were
  settled.
- **Known limitations:** skews and gaps.
- **Terms:** license, access, consent or ethics approval, sensitive data.

Write "Not recorded" for anything unknown, so the gap stays visible.

## Validation

How you'll verify the dataset is correct *before* relying on it:
- class balance check (counts per class within tolerance),
- no train/test leakage (member RIDs disjoint across partitions),
- bag parity (downloaded bag RIDs == catalog member RIDs),
- expected total member count.

## Consumption

Who uses this downstream: which experiments/configs reference it, and the
version-pinning expectation (always a released label, never dev/"current" in
`configs/datasets.py`).

## Upstream designs

A dataset does not depend on a feature, so it names no upstream **build**
design. Where a split or subsample reads a feature its *elements* carry, link
that element feature with the verb **precondition on members** —
[<feature-slug>](/feature/<feature-slug>.md) — an OKF bundle-absolute link that
records a *data-property* reference, not a build dependency. (Linking it keeps
the relationship traceable; the verb marks it distinct from a true upstream
dependency. A link to a not-yet-written design is fine — OKF tolerates broken
links.)

## Status & links

- **RID + version:** the produced dataset RID and released version.
- **configs/datasets.py:** the `DatasetSpecConfig` entry that pins it.
- **Outcome:** the result against the **Validation** criteria above — did the
  built dataset pass (balance, no leakage, bag parity, counts)? One line:
  **validated** (set `status: Validated`) or which check failed + what you did.
  *Link, don't transcribe:* the counts/parity live in the catalog (read via
  `deriva_ml_list_dataset_members` / `deriva_ml_bag_info`); this records the
  verdict so the doc is self-contained as plan → checks → outcome. Leave blank
  until built.
- **tacit-knowledge.md:** link to journal entries from the build.
```

---

## Examples

```markdown
---
type: Dataset Design
title: CIFAR-10 dev subset
description: >
  500-image stratified subset of cifar10_complete for rapid dev iteration.
tags: [dataset, subsample, cifar-10]
timestamp: 2026-06-22
status: Approved   # Draft | Approved | Built | Validated | Released
slug: cifar10-dev-subset
# This document follows the Open Knowledge Format (OKF):
#   https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md
# `resource` intentionally omitted — abstract specification, not a physical resource.
---

# Dataset Design: CIFAR-10 dev subset

## Purpose
A small, class-balanced CIFAR-10 subset for rapid pipeline validation and
small-data runs, so full-scale compute isn't spent debugging plumbing.

## Requirements
- **Source data:** `cifar10_complete` @ `1.0.0` (Image members).
- **Target size & composition:** 500 images, 50 per class, all 10 classes.
- **Element types:** `Image` (already registered).
- **Balance constraints:** exactly 50 per `Diagnosis`/class label; stratify on
  the class column.

## Structure plan
- **Pattern:** subsample (single stratified output, no partitioning).

### Datasets produced

| Dataset (name / slug) | Dataset_Type tags (Role / Content / Origin) | Description | Members — what's in it |
|---|---|---|---|
| `cifar10_dev` | Role `Complete`, Content `Labeled` + `CIFAR_10`, Origin `Subsample` (auto-applied by `subsample`) | 500-image class-balanced CIFAR-10 subset for rapid pipeline validation and small-data runs | `Image` members only — 500 images, exactly 50 per class across all 10 classes, drawn from `cifar10_complete` @ `1.0.0` by stratified sampling on the class label |

*(This subsample is a derived dataset, so the design has no Dataset card section;
its description points to `cifar10_complete`'s card. A split design would list several rows here — e.g. `cifar10_train` / `cifar10_test`
with Role `Training` / `Testing`, Origin `Split_Partition`, and Members noting the
disjoint per-class partition of the parent. This subsample produces just one.)*

## Validation
- Counts: 50 ± 0 per class, 500 total.
- Leakage: N/A (single output, not a split).
- Bag parity: downloaded bag Image RIDs == `list_dataset_members` Image RIDs.

## Consumption
- Used by the `*_quick` / small-data experiments in `configs/experiments.py`.
- Pinned in `configs/datasets.py` as a released version (e.g. `0.1.0`), never
  a dev label.

## Upstream designs
No build dependency — a dataset doesn't depend on a feature. The subsample
stratifies on the class label its Image elements already carry — **precondition
on members** [class-label](/feature/class-label.md) (an element-feature
data-property reference, not a build dependency).

## Status & links
- **RID + version:** (filled after the build)
- **configs/datasets.py:** (filled after the build)
- **Outcome:** (filled after the build — e.g. "Validated: 50 ± 0 per class, 500 total, no train/test overlap")
- **tacit-knowledge.md:** (filled after the build)
```
