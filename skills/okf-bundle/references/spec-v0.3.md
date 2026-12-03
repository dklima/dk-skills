# OKF v0.3: the format

Condensed from the specification. The authority is
https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md.
Fetch it when a detail matters, and never answer a conformance question from
memory. This file exists so routine authoring needs no fetch.

The old `GoogleCloudPlatform/open-knowledge-format` repository is deprecated and
stops at v0.2. Do not fetch it.

## Contents

- [Bundle structure](#bundle-structure)
- [Concept documents](#concept-documents)
- [Provenance, trust, lifecycle](#provenance-trust-lifecycle)
- [Actor convention](#actor-convention)
- [Links and paths](#links-and-paths)
- [Reserved files](#reserved-files)
- [Attested Computation](#attested-computation)
- [Conformance](#conformance)

## Bundle structure

A directory tree of markdown, distributed as a git repository (recommended),
a tarball, or a subdirectory of a larger repository. Two filenames are
**reserved** and are not concepts: `index.md` (a directory listing) and
`log.md` (an update history).

A file is a **concept** when it ends in `.md`, is not reserved, and has
frontmatter with a non-empty `type`. A `.md` file without frontmatter or without
`type` is not a concept: consumers skip it, and it does not affect conformance.
That is how `README.md` and `AGENTS.md` live in a bundle. A file that does not
end in `.md` is an **asset**. Dot paths are not part of the bundle.

A `references/` subdirectory is a convention for material a concept points at,
not a requirement.

## Concept documents

Frontmatter syntax, so every tool reads the same values:

- the file starts with a line that is exactly `---`;
- the block ends at the next `---` line;
- it parses as YAML 1.2 with the core schema;
- no duplicate keys; no custom YAML tags;
- quote values that look like numbers or booleans, e.g. `okf_version: "0.3"`;
- a producer that edits a file does not re-serialize values it did not change.

| Field | Status | Notes |
|---|---|---|
| `type` | REQUIRED | Producer-chosen, no central registry. Pick something descriptive: `API Contract`, `Data Model`, `Playbook`. Consumers MUST accept unknown types. |
| `title` | Optional | Display name; consumers may fall back to the filename. |
| `description` | Optional | One sentence; index files reuse it. |
| `resource` | Optional | URI of the underlying asset the concept describes. |
| `tags` | Optional | A list of short strings, not a comma-split scalar. |

`type` is the only key always required: a concept with only `type` is
conformant.

The body is CommonMark with GFM tables and `[^label]` footnotes; producers do
not depend on other extensions. Conventional headings with defined meaning:
`# Schema`, `# Examples`, `# Computation`.

**Extensions.** Producers MAY add keys at any level, including inside `sources`
entries, `generated`, `verified`, `executor` and `attester`. Consumers MUST NOT
reject unknown keys. Name your own keys `x-<producer>-<name>`, e.g.
`x-acme-owner`; future versions will not define keys starting with `x-`.

## Provenance, trust, lifecycle

All optional. Absence carries meaning and is never a rejection.

**Timestamps.** The timestamp keys are `generated.at`, `verified[].at`,
`stale_after`, `sources[].last_modified`, `usage_window.from` and
`usage_window.to`. Each value is RFC 3339 in one of two forms:

| Form | Example | Meaning |
|---|---|---|
| date-time | `"2026-06-30T14:00:00Z"` | that instant |
| date only | `"2026-06-30"` | the start of that day in UTC |

A quoted string and a YAML-native timestamp are both valid. A date-time without
an offset is invalid. Producers SHOULD use the date-time form for `generated.at`
and `verified[].at`, because consumers compare them.

**`sources`** is a list of entries. The bare-mapping shorthand is legal only for
`verified`, so write the dash.

- `resource`: REQUIRED per entry. An absolute URL, a path in the bundle, or a
  scope descriptor a consumer cannot follow (e.g. `all queries in project X`).
- `id`: optional, but SHOULD be present when the body cites the source. It is
  the footnote label used for per-claim attribution.
- `title`, `author`, `usage_count`, `last_modified`: optional credibility
  signals. `usage_window: { from, to }` is written once as a sibling of
  `sources` and frames every `usage_count`. `usage_count` reads as liveness, not
  as a score.

**`generated: { by, at }`** records who wrote the concept and when. `by` is
REQUIRED. `at` is the time of the **last meaningful change** to the content; a
formatting, whitespace or link-repair edit does not move it. `by` follows the
actor convention.

**`verified`** is a list of verification events. `by` and `at` are REQUIRED in
an event, and consumers ignore an event that lacks either. A single verifier may
be written as one `{ by, at }` mapping without the dash; consumers MUST treat a
bare mapping as a one-item list.

**Trust tiers derive ONLY from current verification events.** An event is
current when its `at` is at or after `generated.at`, or when `generated` is
absent. Earlier events are history.

| Current events | Tier |
|---|---|
| none | Unverified |
| non-`human:` actors only | Machine-confirmed |
| a `human:<id>` actor | Human-reviewed |

`generated.by` confers no tier, whoever wrote it. The spec says nothing about
whether the verifier may be the author. That is a local decision, and
`conventions.md` argues for requiring independence. A rewrite after a human
review drops the concept back to Machine-confirmed until a human confirms the
new text.

**`status`** is `draft`, `stable` or `deprecated`. Absent means `stable`. A value
outside that vocabulary is not `stable`: consumers filter the concept out of
"current knowledge" and show the raw value.

**`superseded_by`** is optional: one path to the concept that replaces this one.
It has meaning only with `status: deprecated`. Consumers that filter to current
knowledge SHOULD follow it. To retire a concept, keep the file, set
`status: deprecated`, and add `superseded_by` when a replacement exists. When
you move or rename a concept, keep a short deprecated concept at the old path so
stored links keep working.

**`stale_after`** is an absolute instant; the concept is stale when
`now >= stale_after`. Stale means "check the content again", not "the content is
false". An empty or null value is the same as an absent key, and a consumer MUST
NOT treat a value it cannot parse as fresh. The spec only defines the field;
acting on it is the producer's job.

## Actor convention

Fields that record an identity (`generated.by`, `verified[].by`,
`sources[].author`) use one convention:

| Form | For |
|---|---|
| `<producer>/<version>` | tools, e.g. `reference_agent/gemini-2.5-pro` |
| `human:<id>` | a person, e.g. `human:dk@kyndryl.com` |
| `team:<id>` | a group, e.g. `team:finance-fpa` |
| `process:<id>` | automation |

Other schemes are allowed and count as non-human. Only `human:` gives the
Human-reviewed tier: a `team:` actor in `verified` gives Machine-confirmed,
because a team name does not identify the person who did the check.

## Links and paths

Resolution of a link target or a path field:

1. a value with a URI scheme (e.g. `https:`) is an absolute URL;
2. a value starting with `/` resolves from the bundle root;
3. any other value resolves from the directory of the file that contains it.

Both in-bundle forms are valid and consumers MUST resolve both. The spec
recommends neither. A value that resolves outside the bundle root is external,
and consumers MUST NOT read it from the local file system. Targets are URI
references: percent-encode spaces (`my%20concept.md`) and note that paths are
case-sensitive.

A link refers to a concept when it resolves to a concept file, ignoring any
`#fragment`. Only `[text](target)` and reference-style links are links; other
syntaxes such as `[[wikilinks]]` are not. A link asserts an untyped, directed
relationship; the prose around it says which kind. Broken links are accepted:
the target may be knowledge nobody has written yet.

The path-valued fields are `resource`, `sources[].resource`, `computation`,
`executor.resource`, `attester.resource` and `superseded_by`. A
`sources[].resource` may instead be a scope descriptor, which is not a path.

**Compatibility with v0.2.** When a path field value without a leading `/` does
not resolve from the file's directory, and the bundle declares `okf_version` 0.2
or earlier or declares no version, a consumer MAY try the bundle root instead.
The fallback exists to read old bundles. Do not rely on it when writing v0.3.

The bundle graph has two kinds of edge: a link from a concept to a concept, and
a path field that resolves to a concept. The directory tree is the only source
of parent/child structure.

## Reserved files

**`index.md`** is a directory listing. An index in a subdirectory has **no**
frontmatter. The bundle-root `index.md` MAY carry frontmatter with these keys:
`okf_version` (a quoted string), `title`, `description` (one sentence about the
scope, used to pick a bundle), `license` (an SPDX expression or a path to a
license file). Extension keys are permitted there too; they apply to the bundle,
not to the concepts in it. A producer that regenerates the file MUST keep the
existing frontmatter.

The body groups entries under headings:

```markdown
# Section heading

* [Title](path) - the linked concept's description
```

**`log.md`** has NO frontmatter and holds date-grouped entries, newest first:

```markdown
# Update Log

## 2026-05-22
* **Update**: Added a reference for [Customer Metrics](/tables/customer-metrics.md).

## 2026-05-15
* **Initialization**: Created foundational directory structure.
```

Date headings **MUST** use ISO 8601 `YYYY-MM-DD`. That is the only hard
requirement in the log section; newest-first ordering and the leading bold word
are convention.

## Attested Computation

`type: Attested Computation` adds:

| Field | Status | Notes |
|---|---|---|
| `runtime` | REQUIRED | Producer-chosen; no registry. It fixes what `parameters` mean and how executor and attester read the computation. |
| `parameters` | Optional | List of `{ name, type, required }`. `name` and `type` are REQUIRED per entry; `required` defaults to `false`. Common types: `string`, `integer`, `number`, `boolean`, `date`, `timestamp`. |
| `computation` | Optional | Path to a file holding the computation. Absent means the body's `Computation` section holds it. |
| `executor` | Optional | `{ resource, receipt }`. `resource` names run instructions; `receipt` lists the fields a run must return, the evidence an attester inspects. |
| `attester` | Optional | `{ resource }` naming deterministic, non-LLM code that takes a receipt and returns a verdict. |

Consumers MUST NOT show a value as attested when the concept has no `runtime`
or no `attester`. Discovery is by a scan of frontmatter.

**The computation locator.** With `computation` present, the computation is that
file. With it absent, the computation is the first fenced code block in the
section headed `Computation`, at **any ATX heading level**; the section ends at
the next heading of the same or a higher level. No fenced block means the
computation is missing and the concept is not attestable. Producers SHOULD put
exactly one fenced code block in that section.

**The binding rule that is easy to break:** an agent may only supply *values*
for the declared `parameters`, and **MUST NOT** author or edit the computation.
So every hole in the computation body must correspond to a declared parameter,
or the document cannot be executed at all.

## Conformance

A bundle is conformant with OKF v0.3 when:

1. Each frontmatter block in a `.md` file under the bundle root parses as a YAML
   mapping.
2. Each reserved file agrees with the index and log rules above.

A `.md` file without frontmatter or without `type` is not a concept and does not
make the bundle non-conformant. Validators SHOULD warn about it, which is what
the HOUSE half does.

Consumers MUST NOT reject a bundle for: missing optional fields, unknown `type`
values, unknown extension keys, broken links, or a missing `index.md`. They MUST
resolve both link forms, MUST NOT read values outside the root from disk, and
MUST NOT reject unknown keys at any level. They treat a null, empty string or
empty list as absent; accept one item where the field is a list; ignore a family
entry that lacks its REQUIRED key (and SHOULD warn); and keep a value outside a
defined vocabulary (and MAY warn).

That constrains *consumers*. It does not stop an author from checking their own
bundle harder, which is the entire basis for the house half of the gate.
