# Background

Gene expression in bacteria begins with an RNA polymerase transcribing portions of its genomic DNA into RNA copies. For messenger RNAs (mRNAs) that encode proteins, a ribosome then binds to a start codon in the mRNA and translates its nucleotide sequence into an amino acid sequence until it encounters a stop codon. Because the pool of ribosomes in a cell is limited, start codons on different mRNAs compete for ribosome binding, and the rate of translation initiation at a gene's start codon is an important determinant of how much protein it will produce relative to other genes.

OSTIR uses a thermodynamic model developed by Salis et al. (2009) to predict the relative rate of translation initiation from different start codons in bacterial mRNAs. This model assumes that the rate of translation initiation is related to the free energy change required for the ribosome to bind to a given start codon on an mRNA.

This energy is broken down into several different components that can be calculated using mRNA folding/interaction energies or derived from experiments. OSTIR used [ViennaRNA]() for RNA structure calculations. 

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}">

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{start\:codon}">

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{spacing}">

**mRNA unfolding**\
<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA}">)

The energy required to unfold any structure that is present in the mRNA on its own in order to allow the ribosome to bind. This energy is calculated from an RNA folding program.

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{standby\:site}">

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}">, <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}">

We can combine these to calculate the total free energy change of ribosome binding to a given start codon:

(<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{total} = \Delta G_{mRNA:rRNA} + \Delta G_{start\:codon}"> + \Delta G_{spacing} - \Delta G_{mRNA}"> - \Delta G_{standby\:site} ).

expression = log(K)*e^(  -β(dG_mRNA:rRNA-H+dG_spacing+dG_start_codon-dG_mRNA-dG_standby_site )  

Although this model should apply for any bacterial species, OSTIR is specifically parameterized based on experiments with _E. coli_.

If we use OSTIR to calculate (MG1655) (not all of which is expressed as mRNA)

# References

Salis HM, Mirsky EA, Voigt CA. (2009) Automated Design of Synthetic Ribosome Binding Sites to Control Protein Expression. *Nat. Biotechnol.* **27**:946–950. https://doi.org/10.1038/nbt.1568.