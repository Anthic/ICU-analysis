---
title: "Introduction outline (JBI)"
type: outline
target: Claude Doc "Introduction - Age-Related Coverage of Conformal Prediction in ICU Mortality (JBI format)"
created: 2026-11-27
target_words: 800-900
status: draft (stops 1-3 overridden, see knowledge/_meta/gate-overrides.log)
---
## Thesis
Pooled class-conditional conformal prediction can look valid for deaths and survivors overall while covering them unequally by age in ICU mortality prediction, and equalising that coverage has a cost in predictive value that existing work, mostly non-clinical, has not measured.

## Claim chain
ICU mortality models need uncertainty estimates -> conformal prediction supplies sets with a marginal guarantee, and has been used in ICU-type outcomes -> a marginal guarantee is weak when mortality is about 10%, which class-conditional calibration repairs for the pooled population -> pooled class-conditional coverage can still differ by group, and group differences in clinical ML are documented -> equalising coverage is group-specific thresholding, with consequences for predictive value -> three preprints address parts of this outside ICU, none the whole question -> our aims.

## Sections (paragraphs)
P1 clinical need / P2 conformal prediction in ICU / P3 marginal vs class-conditional / P4 group differences and equalising / P5 closest work + gap / P6 aims and contributions
