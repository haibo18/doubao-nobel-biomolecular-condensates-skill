# Biomolecular condensates and intracellular liquid-liquid phase separation: membraneless organelles, multivalent interactions and disease links

- Date: 2026-12-04 05:09 (Asia/Shanghai)
- Field: Chemistry (Biophysical / Chemical Biology interface)
- Status: Open — formal statement, NOT proved

## Background

Biomolecular condensates are micrometer-scale intracellular assemblies that are not enclosed by a lipid membrane. They often form when proteins, RNA and other biopolymers spontaneously concentrate through weak, multivalent interactions via liquid-liquid phase separation (LLPS). Representative examples include the nucleolus, stress granules and germ granules, which are membraneless organelles.

Verified milestones:

- In 2009, Clifford P. Brangwynne and Anthony A. Hyman collaborated at the Max Planck Institute of Molecular Cell Biology and Genetics (MPI-CBG) in Germany and published a study of P granules in Caenorhabditis elegans embryos in Science. They showed that these RNA- and protein-rich granules behave like liquids: they can fuse, drip like droplets, and FRAP (fluorescence recovery after photobleaching) experiments showed highly dynamic internal molecular exchange. This was the first time a liquid-liquid phase separation mechanism was used to explain intracellular assemblies.
- In 2011, Brangwynne and colleagues further showed that the nucleolus in Xenopus laevis oocytes also has water-droplet-like viscous fluid properties.
- In 2012, Li and colleagues demonstrated that various synthetic multivalent macromolecules (multi-domain proteins, RNA, etc.) can phase-separate in aqueous solution through intermolecular interactions, forming micrometer-scale droplets.
- In 2017, Banani, Lee, Hyman and colleagues published a review in Nature Reviews Molecular Cell Biology, and Shin and Brangwynne published a review in Science, systematically establishing the concept of "biomolecular condensates" and unifying membraneless organelles within the phase-separation framework.

Mechanistically, the main driving force of phase separation is multivalent interactions: macromolecules carry multiple binding sites, and together with molecular flexibility they produce dynamic, reversible liquid-like condensation. Condensates can enrich specific substrates and act as reaction zones for signaling or transcriptional regulation; their assembly and disassembly are controlled by post-translational modifications and other regulators.

## Proposition

Core open problem: can a unified physical-chemical framework for phase separation quantitatively characterize the relationship between a condensate's composition, material properties (viscosity, surface tension, molecular exchange rate) and biological function, and define the conditions under which a reversible liquid-like condensate transitions into abnormal solid-like aggregation?

- Sequence-interaction-phase diagram: how sequence features of protein disordered regions, low-complexity domains and nucleic acids predict the critical conditions for phase separation and the resulting condensate properties.
- Functional causality: whether condensate formation is merely correlative, or causally regulates transcription, RNA processing, signal transduction, DNA repair and other functions.
- Disease links: how uncontrolled condensates that transition from a liquid state into insoluble solid aggregates relate to pathologies such as amyotrophic lateral sclerosis (ALS) and other neurodegenerative diseases, as well as cancer.

## Expected Contribution

- Clarifying the mechanism and causality would provide a unified physical-chemical language for intracellular compartmentalization, gene-expression regulation and membraneless organelle function.
- Phase-separation-based design could enable artificial condensates, programmable biomaterials, and drug-discovery strategies targeting abnormal condensates.
- A quantitative understanding of condensate maturation, solidification and pathological aggregation would support intervention strategies for neurodegenerative diseases and related conditions.

## Limits and Risks

- Some early conclusions relied on in vitro systems and overexpression conditions; reproducibility and quantitative thresholds in the native cellular environment remain disputed, and a number of previously claimed "phase separation" cases have been revisited within the field.
- The liquid-like properties, composition and function of condensates differ greatly across systems and cannot be described by a single phase diagram.
- Disease causal chains are not complete: observing an association between condensates and pathological aggregation does not prove it as the pathogenic mechanism.
- In public 2025 chemistry-prize predictions and the Clarivate chemistry shortlist, scholars such as Brangwynne and Hyman were mentioned repeatedly; this repository does not claim they have received the Citation Laureate award or a Nobel Prize. As of this build, the field has not been awarded the Nobel Prize in Chemistry.

## References

- Fudan University, Chen Guosong-Jiang Ming group: literature note on artificial condensates enhancing translation of target mRNA in living cells (includes the history of P granules and the condensate concept), https://chenjiang.fudan.edu.cn/dc/7a/c54868a777338/page.htm
- Zhang Changsheng, Lai Luhua: Physiochemical Mechanisms of Biomolecular Liquid-Liquid Phase Separation, Acta Physico-Chimica Sinica 2020, 36(1): 190705, http://www.ccspublishing.org.cn/article/doi/10.3866/PKU.WHXB201907053
- Kepuchina: Intracellular phase transition: a new approach to "thawing" ALS patients, https://www.kepuchina.cn/health/disease/201909/t20190917_1111517.shtml
- Alberti, Simon; Hyman, Anthony A.: Biomolecular condensates at the nexus of cellular stress, protein aggregation disease and ageing, Nat Rev Mol Cell Biol, DOI: 10.1038/s41580-020-00326-6, https://www.nstl.gov.cn/paper_detail.html?doi=10.1038%2Fs41580-020-00326-6
- Scientific American Chinese edition (Huanqiu Kexue): The small clusters in the brain are reshaping drug discovery, https://www.huanqiukexue.com/?p=2266
- Jiefang Daily / Toutiao: 2025 Nobel Chemistry predictions and observations on Chinese chemists (background on the chemistry Citation Laureate shortlist), http://m.toutiao.com/group/7558603356705489418/

## Repository Structure

- `README.md`: Chinese abstract (this file's counterpart).
- `README.en.md`: English abstract, aligned section by section with the Chinese version.
- `Topic.lean`: Lean 4 open-proposition stub (`sorry` marks an open goal, not a completed proof).
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`.
- `lean-toolchain`: Lean 4 toolchain version.
- `.gitignore`: ignores build artifacts.
- `CHANGELOG.md`: version changelog (bilingual).

## Honesty Boundary

"Nobel-track" is a topic selection based on public research prominence, impact and existing milestone evidence; it is not a prize prediction, and this repository does not represent original research output. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not denote a completed proof. No credentials or tokens are written into this repository.

## License

Apache-2.0.
