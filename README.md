# AAS MRT format specification (draft)

This repository holds a draft of a complete, written specification for the AAS
Machine-Readable Table (MRT) format: [mrt-specification.md](mrt-specification.md).

It is **not an official AAS document**. The official sources are the
[AAS MRT pages](https://journals.aas.org/mrt-overview/) and the CDS
[Standards for Astronomical Catalogues](https://vizier.cfa.harvard.edu/vizier/doc/catstd.htx)
they refer to.

## Why it exists

The published MRT standard is incomplete and imprecise in places. Anyone writing an MRT
reader or writer has to guess at the gaps, and the guesses differ.

## How it was written

The first draft was written by Claude (an AI model) from the AAS and CDS pages, the
astropy MRT reader and writer, and the decisions made in astropy PRs. Tom Aldcroft
then read it through and edited it. It has not yet been checked line by line by an MRT
expert.

## What is in the document

- The format itself, using MUST / SHOULD / MAY in the RFC 2119 sense: file structure, the
  Byte-by-byte Description, units, labels, explanations (limits, null flags, order flags),
  notes and the data section.
- Statements marked **[astropy]**, which describe what the astropy reader and writer do.
  These are kept in the document on purpose for now, because the spec and the astropy
  implementation are being developed together.
- A list of decisions taken in astropy discussions that the published standard does not
  state (§12), with their sources.
- Known defects in astropy and open questions (§13).

The aim is to separate the two parts later: a standalone specification that does not
mention astropy, and astropy documentation that says what is implemented and where it
differs. When the specification is stable, the intent is to offer it to the AAS as a
starting point for a specification on the AAS website.

## Versions

[mrt-specification.md](mrt-specification.md) in this repository is the only maintained
version of the specification. The status line at its top gives the draft number and
date, and the git history records every change. Commits that follow an astropy PR say
which PR the change comes from.

The specification was first drafted in a Google Doc, which is no longer maintained. The
first commit here is the unmodified markdown export of that document, at Draft 2
(2026-11-24).

## Review and contributions

The plan from issue [#20961](https://github.com/astropy/astropy/issues/20961) is to review
the document in two passes:

1. Agreement with the AAS standards and current working practice, by AAS data editors.
2. Agreement with the astropy implementation, by astropy maintainers.

When an astropy PR settles a question about the format, the specification is updated in
the same step. Discussion of the specification as a whole belongs in issue #20961.
Comments on specific passages, and proposed changes, go in an issue or pull request here.
