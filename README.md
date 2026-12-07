### About our project ###

State the research goal, explain why you chose the approach presented, and describe alternative approaches 
that could be considered. If you tested and rejected any alternatives, explain why.

Our research goal was to investigate the given genes and understand their connection to one another. We chose
the presented approach because it blended the data we were given with the tools we learned in class, and allowed
us to implement the tools in a different context, exemplifying their applicability. Other approaches include
using other coding tools and alternative coding commands. We were familiar with the coding tools and commands
we used throughout the semester, so we stuck with those for this project.

Computational methods used: 
- NCBI BLASTn - Uses the NCBI database to search against nucleotide sequences to find matching genes. It's a local alignment and will show most like regions.
- MAFFT - Finds conserved regions & variable sites such as SNPs and indels.
- IQ-TREE - Uses Best-Fit-Substitution model and infers maximum likelihood trees with 1,000 ultrafast bootstraps.
- ASTRAL - Considers incomplete lineage sorting, and builds a species tree from the multispecies coalescent.

Analysis Workflow:
1. Download: open the group_4 FASTA files provided
2. Identify loci: BLASTn each locus to be able to name the function and gene
3. Align: MAFFT the 10 loci and concatenate them
4. Gene trees: IQ-tree per locus, best model, ML tree, log-likelihood
5. Concat tree: IQ-TREE partitioned analysis of all loci put in together
6. Species tree: ASTRAL on the 10 gene tree and compare with distances
7. Analyze similarities and differences between astral and concatenation trees.


Bibliography:
- Barba Montoya, J. (2026). Lecture 17: Sequence Alignment, (https://github.com/josebarbamontoya/fordham_bioinformatics/blob/main/class_17/mafft_msa_tutorial.sh).
- Barba Montoya, J. (2026).Lecture 18: Intro to BLAST and BLAST+, (https://github.com/josebarbamontoya/fordham_bioinformatics/blob/main/class_18/blast_search_tutorial.sh).
- Barba Montoya, J. (2026). Lecture 25: NGS phylogenetics II, (https://github.com/josebarbamontoya/fordham_bioinformatics/tree/main/class_25).
- OrthoMaM database (https://orthomam.mbb.cnrs.fr/orthomam_v4/)
- MAFFT (https://mafft.cbrc.jp/alignment/software/).
- BLASTn (https://blast.ncbi.nlm.nih.gov/Blast.cgi).
- ASTRAL (https://github.com/smirarab/ASTRAL).
- IQ-TREE (https://iqtree.github.io/).
