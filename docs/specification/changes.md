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

*Items 1 to 3 recorded 2026-12-04; item 4 recorded 2026-12-12.*

LIDC-Hybrid-100 v1.0.0 ([10.5281/zenodo.19582717](https://doi.org/10.5281/zenodo.19582717){target="_blank" rel="noopener"}) is retained unchanged. Four documentation issues are recorded here. None affects the validator result: the archived package satisfies the 21 machine-checkable requirements of the Full profile under validator 1.2.1, reproduced on 2026-12-04, because the validator does not check any of the affected fields.

**1. `DeIdentification.Tool` names a format converter.** The LIDC-IDRI images distributed by The Cancer Imaging Archive (TCIA) were already de-identified when obtained for this dataset. All 100 imaging sidecars (`*_ct_img.json`) record `dcm2niix` as the DICOM-to-NIfTI converter (`ConversionTool`) and `2026-04-11` as the conversion date (`ConversionDate`). Those values also appear in the de-identification block, as `DeIdentification.Tool` (`dcm2niix (BIDS anonymize)`) and `DeIdentification.Date`. dcm2niix did not de-identify the images, and neither value records how or when they were de-identified. The source materials used to prepare this release do not identify the upstream de-identification tool or date. The `Method` entry does not establish which protocol was applied, and `VerifiedBy: LIDC-IDRI data release` identifies the release without documenting a verification step. Under [MD-0007](https://github.com/vids-standard/vids-standard/blob/main/governance/MD-0007.md){target="_blank" rel="noopener"}, `DeIdentification.Tool` names only the tool of the de-identification act, and a local conversion date is not recorded as a de-identification date.

**2. Duplicated nodule characteristic ratings.** Across all 224 nodules in the 89 segmentation sidecars (`*_ct_seg.json`), `Morphology.Malignancy_rating` and `Morphology.Texture_rating` repeat the corresponding reader means from `LIDC_Characteristics`, rounded to two decimal places. All 448 comparisons agree. Use `LIDC_Characteristics` for analysis because it contains the individual ratings, mean and reader count. Counting the `Morphology` entries as additional ratings would count the same observations twice.

**3. Certification wording in the quality summary.** The dataset-level file `quality/quality_summary.json` contains `CertificationStatement` ("This dataset meets VIDS Full profile requirements. ...") and `CertifiedBy` (naming Princeton Medical Systems as dataset curator, dated 2026-04-12). These fields do not establish VIDS certification. Specification v1.0.1 removed both fields under [MD-0006](https://github.com/vids-standard/vids-standard/blob/main/governance/MD-0006.md){target="_blank" rel="noopener"}. For this file, rule Q002 checks only that it exists; it does not evaluate the certification statement or who signed it. The same file's `ValidationResults` block is an unfilled placeholder ("Pending", validator 1.1); the current result is the validator 1.2.1 re-run stated above.

**4. Four readers per scan and masks per nodule.** Four radiologists read each scan. All 89 segmentation metadata files say `n=4` in `Provenance.AnnotationProcess.Method` and "4-reader annotations" in `Description`. To find the count for an individual nodule, use `n_readers` as follows:

- Under `ConsensusMethod`, `n_readers` counts the masks combined for that nodule. Counts ranged from 2 to 7. A value of 7 means seven masks contributed. The field does not identify how many distinct radiologists marked the nodule.
- Under each entry in `LIDC_Characteristics`, `n_readers` counts the recorded ratings. For example, `sub-0424`, `nodule_001` has two malignancy ratings, 3 and 2. Its `n_readers` is 2 and its `mean` is 2.5.

The consensus calculation used each nodule's actual mask count. A voxel was included when at least half the masks marked it. For 71 of the 224 nodules, there were two masks, so a voxel marked by either mask was included.

In `quality_summary.json`, the Dice method says "Dice Coefficient (pairwise between 4 readers)". Each comparison used two masks for the same nodule. The "reader pairs" count in each scan's QC note adds up those comparisons across all nodules in that scan.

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
