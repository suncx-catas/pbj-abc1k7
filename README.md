English | [中文](README_CN.md)

# Multi-Omics Evidence Links *ABC1K7* to Defense Release and Carbon Reallocation in Coconut Domestication

**Authors:** Ninghuan You†, Huangsheng Ling†, Jing Chen, Wenrao Li, Mengxing Huang, Yu Zhang, Hongxing Cao*, Chengxu Sun* (`suncx@catas.cn`, ORCID: `0009-0007-9841-9000`)  
**Affiliations:** Coconut Research Institute (CRI-CATAS), Henan University, Haikou Affiliated Hospital of Central South University Xiangya School of Medicine, Hainan University  
**Target Journal:** *Plant Biotechnology Journal* (PBJ)  
**Version:** PBJ V39.1 (2026-06-18)

## Highlights

- **Five-Layer Multi-Omics Integration:** Combines X-ray CT phenomics (7,686 DICOM slices, ~1,200 HU dynamic range), widely targeted & untargeted metabolomics, TMT proteomics, transcriptomics, and population genomics.
- **Defense-to-Growth Metabolic Reallocation:** Landrace CK invests in flavonoid glycoside chemical defense and thick shells (7.9 mm), whereas domesticated dwarf W5 redirects carbon toward nucleotides and amino acids (e.g., dIMP 34.6×, L-proline 4.1×) with accelerated endosperm development.
- **Quantitative Metric for Developmental Canalization:** Transcriptomic coefficient of variation (CV) across 34 core flavonoid enzymes captures tight canalization in CK at TP2 (CV = 0.172) versus artificial selection–driven decanalization in W5 (CV = 0.485, +182%) and W6 (CV = 0.579).
- ***ABC1K7* Selective Sweep:** Population genetics converges selection signals on Chr5:19.75–20.35 Mb harboring the *ABC1K7* Y→F mutation (π ratio peak = 28.7; CDI-core ROH carried by 76% of W5 vs. 59% of CK).

> ⚠️ **Coordinate under verification — ABC1K7 locus:** The Chr5 ~20 Mb coordinate cited here is under verification and should not be cited as settled. A candidate locus at Chr5 ~44.4 Mb (COCNU_11G011440) is being checked; no conclusion has been reached.

## Abstract

We integrated five complementary omics layers—CT phenomics, metabolomics (widely targeted and non-targeted), transcriptomics, TMT proteomics, and population genomics—to dissect fruit development differences between improved coconut dwarf cultivars (W5, W6) and the progenitor tall landrace (CK). A quantitative CT developmental clock spanning ~1,200 HU tracked four tissue compartments non-destructively. CK accumulated flavonoid glycosides with tightly canalized transcriptional regulation (TP2 core enzyme CV = 0.172), whereas W5 exhibited regulatory release (CV = 0.485) and redirected carbon to nucleotides and amino acids. Population genomics converged the strongest selective sweep (π ratio = 28.7) on an ancestral low-recombination haplotype block harboring the *ABC1K7* Y→F mutation (Chr5:19.75–20.35 Mb). Our findings demonstrate that directional selection on standing variation drove decanalization of flavonoid defense and reallocated carbon to growth and yield, establishing a replicable multi-omics framework for perennial crop domestication.

## Contents

| Path | Description |
|:-----|:------------|
| `PBJ_V39.1.md` | Full manuscript (PBJ V39.1) |
| `figures/Fig1.png` – `figures/Fig6.png` | Main Figures 1–6 as captioned in the manuscript (Fig1 CT developmental clock, Fig2 metabolomics, Fig3 transcriptomic CV, Fig4 exploratory CT–metabolite correlations at n = 5, Fig5 germination prediction, Fig6 model). Note: there is no dedicated selection-sweep figure; the sweep results are in manuscript Section 2.7 text. Earlier README text mislabelled Fig4/Fig5. |
| `figures/FigS1.png` – `figures/FigS6.png` | Supplementary Figures S1–S6 |

## Related Repositories (CRI-CATAS Coconut Research Platform)

- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — Forward–reverse framework for empirical breeding indicator simplification
- [`icp-24snp`](https://github.com/suncx-catas/icp-24snp) — 24-SNP panel for industrial variety authentication
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — Multi-tissue metabolome atlas of coconut endosperm
- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — Multi-omics dissection of the liquid-to-solid endosperm transition
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — Transcriptional streamlining and post-transcriptional uncoupling
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — Cross-species meristem functional alignment framework

## License

MIT License

## Correction note (2026-12-13)

CT–metabolite correlation claims have been downgraded in the manuscript: at n = 5 time-point means, the 949 pairs with |r| ≥ 0.8 are exploratory and uncorrected (not significant associations), the abstract's "zero in CK" claim and all partial-correlation results have been withdrawn, and the analysis awaits replicate-level data. The five omics layers are defined uniformly as CT phenomics, metabolomics, transcriptomics, proteomics, and population genomics; only the population-genomic layer points to a locus. The 600 kb interval is termed CDI-core (distinct from the ~5.9 Mb CDI-panel in the 24-SNP panel study). ROH density, Figure S5 CV gradient, fruit sample accounting (25 of 100 fruits unaccounted), and the PRJNA1477953 data-type attribution have been corrected in the manuscript. Verified on 2026-12-13 via the submitter's NCBI Submission Portal account: BioProject PRJNA1477953 ("Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication") is the authors' RNA-seq dataset — 27 samples (W5/W6/CK × TP1/TP2/TP3 × three biological replicates; NovaSeq 6000, paired-end 150 bp, ~6 Gb per sample; BioSample SAMN60825199–SAMN60825225; SRA runs SRR39650742–SRR39650768) — currently under embargo (status: to be released) with a scheduled public release date of 2027-12-31, so its absence from public NCBI search until that date is expected.
