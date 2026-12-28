# Acknowledgments

Open Masorah v0.1 builds on the work of others, gratefully acknowledged. These
are courtesy citations and provenance notes; for the **rights status** of each
component, see [`LICENSE.md`](LICENSE.md).

## Annotators

The four-tier ground truth in this release was transcribed independently by two
Tiberian-trained scholars and adjudicated to a consensus reference:

- **Yosef Ginsberg** (annotator A) — Tiberian-trained transcriber, with prior published work
  on the masorah parva of the Leningrad Codex.
- **Rabbi David Zev Moster, PhD** (annotator B) — Director of the Biblical Hebrew Program at
  the Jewish Theological Seminary and Director of the Institute of Biblical Culture. PhD in
  Biblical Studies, Bar-Ilan University.

Yosef Ginsberg finalized the consensus text on June 19, 2026, and David Moster
endorsed it. All 4,498 letters in the four Tier 1 answer keys (F118B, F119A,
F119B, F120A) come from that text. Each folio JSON in
[`goldens/`](iaa_data/devarim_4folio/goldens/) preserves the verse chunks for
one folio from [the consensus file](iaa_data/devarim_4folio/consensus_gold_positional.json).

## UXLC / Tanach.us

We thank Tanach.us Inc. ([tanach.us](https://tanach.us/)) for transcribing
and maintaining the Unicode/XML Leningrad Codex (UXLC) 2.5. We use UXLC as
the reference for the Tier 2 `cer_vs_uxlc` comparison and to align mark
positions for the Tier 4 UXLC-frame scores. Until June 2026, UXLC also
supplied placeholder text for F119A, F119B, and F120A.

## West Semitic Research Project (WSRP)

Both annotators worked from color photographs of the Leningrad Codex
produced by the West Semitic Research Project (B. Zuckerman et al.).
No photographs are redistributed; the dataset
provides IIIF links for viewing only. Rights in the photographs are asserted by
WSRP; consult the rights holder before reusing the images. (An Internet Archive
copy carries a Public Domain Mark applied by an uploader, not by WSRP.)

## Base manuscript

The Leningrad Codex (Firkovich MS Evr. I B19a, National Library of Russia;
Samuel ben Jacob, ca. 1008 CE) is the base manuscript. Its text is in the public
domain.
