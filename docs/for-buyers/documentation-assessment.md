# Dataset Documentation Assessment

A dataset documentation assessment is a diagnostic review of a medical imaging dataset against the [published assessment methodology](assessment-methodology.md): the 22 dimensions and 1 / 0.5 / 0 scoring published in Muthu and Shalen (arXiv:2604.17525). It surfaces gaps across structure, imaging, annotation, provenance, quality, and ML readiness that might otherwise be discovered only after integration begins. The method is open, so a buyer, a vendor or a third party can carry out an assessment.

It is diagnostic, not determinative. An assessment explains what is missing and what it would take to close the gaps; it does not issue a conformance result.

**Assessment scores describe documentation coverage. The validator determines conformance. Where they appear to disagree, the validator governs.**

## When an assessment is useful

Assessments are most useful in three scenarios:

**Pre-contract due diligence.** A vendor has provided a sample delivery as part of an RFP response. An assessment shows how completely the sample is documented, and what would need to change, before the full contract is awarded.

**Post-delivery review.** A dataset has already been received and integration is underway. An assessment produces a written record of what was delivered, enabling structured remediation discussions with the vendor.

**Internal portfolio assessment.** An organization holds multiple datasets from different sources or eras. Assessments across the portfolio identify which datasets carry the documentation an upcoming regulatory submission will call for, and which require remediation.

## What an assessment covers

Datasets are scored against the 22 published dimensions in six categories, described in the [assessment methodology](assessment-methodology.md):

| Category | Dimensions | What is checked |
|---|---|---|
| [Structure](assessment-methodology.md#structure) | 6 | Dataset marker, description, participant registry, README, subject and session hierarchy |
| [Imaging](assessment-methodology.md#imaging) | 3 | Standardized format, per-image metadata sidecar, consistent file naming |
| [Annotation](assessment-methodology.md#annotation) | 4 | Annotation directory, annotation artifacts, per-annotation sidecar, machine-readable label map |
| [Provenance](assessment-methodology.md#provenance) | 5 | Annotator identity, credentials, tool, date, QC review |
| [Quality](assessment-methodology.md#quality) | 2 | Inter-annotator agreement, quality summary |
| [ML Readiness](assessment-methodology.md#ml-readiness) | 2 | Documented splits, split rationale |

Each dimension is scored 1.0, 0.5 or 0.0 using the published definitions. The total and per-dimension findings describe documentation coverage. The validator separately determines VIDS conformance.

## What an assessment report covers

A structured assessment report usually covers:

- **Executive summary:** the assessment score (X / 22) as documentation coverage, and the largest gaps in one or two lines each. A baseline validator result may also be included; for a dataset not yet structured for VIDS, that result establishes non-conformance and does not substitute for the gap analysis.
- **Documentation coverage breakdown:** per-category scores with notes on each dimension cluster.
- **Operational implications:** the concrete effect on the dataset's usability for the intended use.
- **Remediation path:** the steps required to close the identified documentation gaps, with an effort tier (low, moderate or significant) and the primary dependency. Any validator failures are listed separately, since those are the ones that determine conformance.
- **Context:** how the identified gaps compare with the [published benchmark](../published-benchmark.md) of four public datasets. The same methodology applies to both. The benchmark scores were assigned and adopted by the authors and have yet to be independently replicated.

The validator's raw JSON output should be attached so that anyone can re-validate independently.

## How to carry out an assessment

1. **Gather the dataset or its directory description.** A few sample sidecar JSON files are often enough if the full dataset cannot be examined.
2. **Record the intended use:** prototyping, production, or regulatory submission. This determines the relevant profile (POC or Full).
3. **Score each of the 22 dimensions** with the per-dimension definitions in [vids-benchmarks](https://github.com/vids-standard/vids-benchmarks){target="_blank" rel="noopener"}, and run the [Reference Validator](../validator/index.md) on any part of the dataset already in VIDS form.

## Who can carry out an assessment

Anyone. The VIDS Reference Validator is open source under Apache 2.0, and the published methodology and its per-dimension data are under CC BY 4.0. Nothing in an assessment requires the involvement of Princeton Medical Systems, and two assessors can apply the same published criteria to the same inputs and compare their findings.

Princeton Medical Systems maintains the standard. Its commercial work is separate from the standard, and no VIDS result depends on it. For commercial inquiries, contact [Princeton Medical Systems](https://www.princetonmedicalsystems.com/){target="_blank" rel="noopener"}.

## Related

- [Assessment Methodology](assessment-methodology.md): the 22 published dimensions used in assessments
- [Validation Report](validation-report.md): the validator output for any validation run, PASS or FAIL
- [Reference Procurement Language](sow-addendum.md): contract clauses that make VIDS PASS the acceptance condition
