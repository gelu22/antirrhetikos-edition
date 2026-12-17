# Antirrhetikos — English reading edition data

Machine-readable data of the **provisional English reading edition** of Evagrius Ponticus'
_Antirrhetikos_ (CPG 2434), published at <https://antirrhetikos.app>. Each git tag
`v<edition-version>` is one frozen edition snapshot and matches the edition version recorded in
`data/metadata/editions.json`. Zenodo archives every GitHub Release of this repository and assigns it a
DOI.

## Status — read this first

- The English text is **machine-drafted by a language model** from Wilhelm Frankenberg's 1912 edition
  and sense-checked by the publisher. It has **not** been verified against the printed 1912 edition,
  against any transcription, or by a Syriac specialist.
- It is a **provisional reading aid**, not a critical scholarly edition. For research, cite Frankenberg
  (1912) and the critical editions of the text, not this dataset.
- Frankenberg's facing Greek column is his **1912 retroversion** from the Syriac, not the lost Greek
  original.

## Contents

| Path                            | What it is                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `data/books/<category>.json`    | The eight books (498 entries in 1.0.0-beta.1): `id`, `sequence`, `sourceNumber` (Frankenberg numbering), English `prompt` and `response`, `scriptureReferences`, bibliographic `sourceWitnesses` locators, `translationId`, `translationVersion`, `editorialStatus`, `rightsStatus`, and optional `uncertaintyNotes` / `notes` / `corrections` |
| `data/metadata/editions.json`   | Edition manifest: base source, translator/reviewer statements, rights status and licence object                                                                                                                                                                                                                                                |
| `data/metadata/changelog.json`  | Edition release history and per-entry `+r<N>` correction notes (the single source of the public `/changelog` page)                                                                                                                                                                                                                             |
| `data/metadata/categories.json` | The eight traditional categories of thoughts in reading order                                                                                                                                                                                                                                                                                  |

Schemas: `src/lib/schemas/corpus.ts`, `src/lib/schemas/edition-manifest.ts` and
`src/lib/schemas/changelog.ts` in the application repository
(`https://github.com/gelu22/antirrhetikos`, the edition source of truth). This data repository is
generated only from a release tag `v*` of that repository.

## What is not in this repository

- **No application code, UI assets, logos or brand assets** — those live in the private application
  repository and are not part of the edition data or its licence.
- **No TAN-Evagrius witness transcriptions.** The Syriac and Greek-retroversion witness layer shown on
  the site is the work of Joel Kalvesmaki (_TAN-Evagrius_, <https://github.com/Arithmeticus/TAN-Evagrius>),
  licensed **CC BY 4.0**, pinned in the edition at commit `324c7418fcd32f9ae10b5799ba250bdd10da0f4d`. It
  is not redistributed here; the `sourceWitnesses` fields above carry only bibliographic locators. For the
  transcription text and its attribution, use the upstream repository.
- **No modern critical-edition material** (for example _Sources chrétiennes_ 640): its translation,
  apparatus and notes are not copied anywhere in this edition.
- **No draft or withdrawn entries** — only entries with `editorialStatus` `machine-drafted` or
  `specialist-reviewed` and `rightsStatus` `cleared`.

## Licence and credits

- **English translation text and editorial notes**: © 2026 Tomasz Paruszewski, licensed
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — see `LICENSE`. The respectful way to
  attribute is to name _Antirrhetikos, English reading edition (provisional)_, the edition
  `antirrhetikos-en-frankenberg-v1`, the version and the entry ID or DOI of the release you used, and to
  indicate changes if any.
- **Wilhelm Frankenberg**, _Euagrius Ponticus_ (Berlin: Weidmann, 1912): public domain. Its Syriac text is
  the base of this edition; its Greek column is a retroversion, not the lost Greek original.
- **World English Bible (WEB)**: public domain; Scripture wording usually follows WEB, with some entries
  following Septuagint or Syriac readings as recorded in their notes.
- **TAN-Evagrius** by Joel Kalvesmaki (CC BY 4.0) is credited as a source of the witness layer on the
  site; its transcriptions are not included in this repository.

Application source code, logos, icons and brand assets are excluded from the CC BY-SA 4.0 licence above.

## Releases and citation

1. Every edition release tag `v<version>` in the application repository triggers an export, committed
   here as a matching annotated tag and GitHub Release.
2. Zenodo archives each GitHub Release and assigns it a DOI (per release and a concept DOI for all
   releases).
3. To cite this dataset, use the Zenodo record of the exact release you used (authors, title, version,
   DOI) and state that the English text is a provisional machine-drafted reading aid.

Archived releases:

- `v1.0.0-beta.1` — version DOI [10.5281/zenodo.25333107](https://doi.org/10.5281/zenodo.25333107),
  concept DOI for all releases [10.5281/zenodo.25333106](https://doi.org/10.5281/zenodo.25333106).
