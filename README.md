# Nabil Islam

Data scientist in Melbourne working on machine learning for genomics and health data.
MSc (Bioinformatics), University of Melbourne.

I trained as a biologist first (molecular biology, physiology, anatomy, and a
year-long Honours project with RNA-seq and wet-lab validation), then moved into
maths and software. So I can frame the biological question, build the model and
the pipeline, and check whether the result makes biological sense. A few places
where the biology changed the modelling:

- **Known biology as the starting point.** In neural-tbprof each weight is one
  mutation, initialised from the WHO resistance catalogue and anchored there, so the
  network only departs from known biology where the data clearly support it.
- **Confounding, not discovery.** Candidate resistance variants in the PE/PPE genes
  looked significant until I stratified by lineage and MDR status. *M. tuberculosis*
  is clonal, so most were riding along with resistant lineages.
- **Bench check on a computational result.** In my Honours RNA-seq project, 3'RACE
  validation exposed a growth-media confounder in the expression signal.

- **Now:** summer research intern in the Mao Lab, Melbourne Integrative Genomics.
  Imputing single-cell-level expression from bulk RNA-seq (in progress), with
  mapping of single-cell profiles onto microscopy/spatial sections planned next.
- **MSc project** (Peter Doherty Institute): interpretable neural networks for
  *Mycobacterium tuberculosis* drug resistance, trained on ~45,000 public genomes.

## Projects

| Project | What it is |
|---|---|
| [neural-tbprof](https://github.com/Nabil-Islam/neural-tbprof) | Interpretable per-drug neural networks for TB drug resistance, initialised from the WHO mutation catalogue and benchmarked against TB-Profiler at matched specificity. Now integrated into Unevenly, a web app built by Prof. Lachlan Coin's group at the Doherty Institute. TensorFlow/Keras, tested in CI. |
| [tb-run](https://github.com/Nabil-Islam/tb-run) | Snakemake workflow that downloads and profiles tens of thousands of *M. tuberculosis* runs from ENA/SRA on a SLURM cluster, with containers and run-level QC. |
| [MSc thesis](https://github.com/Nabil-Islam/masters-project) | Thesis and final presentation: discovering novel *M. tuberculosis* resistance mutations. |

## Tools

**ML and stats:** Python (TensorFlow/Keras, scikit-learn, NumPy, pandas, SciPy) · R ·
cross-validation, calibration and leakage audits · stratified hypothesis testing

**Engineering:** Snakemake · SLURM/HPC · Docker / Apptainer · Git and GitHub Actions ·
pytest · Linux and the command line (Neovim)

**Domain:** genomics and variant analysis · bulk and single-cell RNA-seq · antimicrobial resistance

## Contact

[LinkedIn](https://www.linkedin.com/in/btr-nabil-islam/) · [nabil8976@gmail.com](mailto:nabil8976@gmail.com)
