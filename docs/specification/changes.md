# Changes & Errata

This page records changes to the VIDS validator and specification that adopters should be aware of. For the complete technical changelog, see [`CHANGES.md`](https://github.com/vids-standard/vids-standard/blob/main/CHANGES.md) in the standard repository.

## Validator v1.2.x — annotation-sidecar enforcement

!!! warning "Behavior change — a passing dataset may now fail"
    From validator **v1.2.0** (released 2026-05-21), a dataset carrying a `_bbox`, `_cls`, `_lm`, or `_roi` sidecar **without** `VIDSVersion` or a conformant `Provenance` block **passed under validator 1.1.x and fails under 1.2.x**.

**What changed.** Rules **A004** and **A005** were extended to check `VIDSVersion` and provenance completeness on *every* annotation sidecar, across all five spec-defined suffixes (`_seg`, `_bbox`, `_cls`, `_lm`, `_roi`). Earlier validators inspected only `*_seg.json`. Rules **A002** and **A003** were generalized to match.

**Why.** SPEC §10.1 has marked `VIDSVersion` and `Provenance` **REQUIRED** on every annotation sidecar since VIDS 1.0. Validator 1.2.0 expanded enforcement to match those existing requirements — a conformance correction for a previously under-enforced field, not a new requirement. The specification is authoritative; the validator implements it. See the erratum in [§15.3 Backward Compatibility](index.md#153-backward-compatibility).

**Who is affected.** Only datasets that were passing solely because an earlier validator did not inspect their non-segmentation sidecars. No published VIDS dataset is affected — LIDC-Hybrid-100 validates 21/21, and the IDRiD fundus reference implementation validates 15/21, under 1.2.1.

!!! tip "What to do"
    If you have datasets with `_bbox`, `_cls`, `_lm`, or `_roi` sidecars, make sure each sidecar includes:

    - `"VIDSVersion": "1.0"`, and
    - a `Provenance` block with `Annotator.ID` (or `Name`) and `AnnotationProcess.Date` (or `Tool`).

    Then re-run the [validator](../validator/index.md) to confirm. Datasets that already conform need no changes.

## LIDC-Hybrid-100 v1.0.0: known issues

*Recorded 2026-12-04.*

LIDC-Hybrid-100 v1.0.0 ([10.5281/zenodo.19582717](https://doi.org/10.5281/zenodo.19582717){target="_blank" rel="noopener"}) is retained unchanged. Two issues in its sidecar documentation are recorded here. Neither issue affects the validator result: the archived package satisfies the 21 machine-checkable requirements of the Full profile under validator 1.2.1, reproduced on 2026-12-04, because neither affected field is checked by the validator.

**1. `DeIdentification.Tool` names a format converter.** All 100 imaging sidecars (`*_ct_img.json`) record `DeIdentification.Tool` as `dcm2niix (BIDS anonymize)`. dcm2niix converted the source DICOM files to NIfTI; it did not de-identify them, and this declaration must not be read as evidence of how the images were de-identified. The source images come from the LIDC-IDRI collection distributed by The Cancer Imaging Archive (TCIA), which de-identifies the images it hosts. The other fields in the same block (`Method`, `Date`, `VerifiedBy`) should be read according to their stated values; in particular, `Date` (2026-04-11) is not the date of the source de-identification. Under [MD-0007](https://github.com/vids-standard/vids-standard/blob/main/governance/MD-0007.md){target="_blank" rel="noopener"}, `DeIdentification.Tool` names only the tool of the de-identification act.

**2. Duplicated nodule characteristic ratings.** All 89 segmentation sidecars (`*_ct_seg.json`, 224 nodules) record malignancy and texture ratings twice: as summaries in `Morphology.Malignancy_rating` and `Morphology.Texture_rating`, and with the per-reader values in `LIDC_Characteristics.Malignancy` and `LIDC_Characteristics.Texture`. The two never disagree: each `Morphology` value equals the corresponding `LIDC_Characteristics` mean, rounded to two decimal places. Use `LIDC_Characteristics`, which also carries the individual ratings.

**No corrected version.** MD-0007 recorded that its correction to this dataset would be published as a new version under the concept DOI. The Steering Committee has since decided to retain v1.0.0 and document the issues here instead. A corrected version will be issued only if a material downstream consequence, a user requirement or new evidence warrants it.

VIDS verifies that documentation is present and structured; it does not certify a dataset.

## Validator version history

| Version | Released | Notes |
|---------|----------|-------|
| 1.1.0 | 2026-03-28 | Initial public release |
| 1.1.1 | 2026-04-08 | Packaging-only update |
| 1.2.0 | 2026-05-21 | Annotation-sidecar enforcement widened to all five suffixes (see above) |
| 1.2.1 | 2026-06-09 | `D001` (`CHANGES.md`) scoped to the Full profile; current release |

The [online validator](../validator/online-validator.md) mirrors the current CLI release (`vids-validator` on PyPI). To pin a specific version, `pip install vids-validator==1.2.1`.
