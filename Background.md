Gene expression in bacteria begins with an RNA polymerase transcribing portions of its genomic DNA into RNA copies. For messenger RNAs (mRNAs) that encode proteins, a ribosome then binds to a start codon in the mRNA and translates its nucleotide sequence into an amino acid sequence until it encounters a stop codon. Because the pool of ribosomes in a cell is limited, start codons on different mRNAs compete for ribosome binding, and the rate of translation initiation at a gene's start codon is an important determinant of how much protein it will produce relative to other genes.

OSTIR uses a thermodynamic model developed by Salis et al. (2009) to predict the relative rate of translation initiation from different start codons in bacterial mRNAs. This model assumes that the rate of translation initiation is related to the free energy change upon binding of the ribosome to a given start codon on an mRNA.

This energy is broken down into several different components that can be calculated using mRNA folding/interaction energies or derived from experiments. OSTIR uses the open source [ViennaRNA package](https://github.com/ViennaRNA/ViennaRNA) for the necessary RNA energy calculations. 

The energy components are:

**Ribosome binding to the mRNA**\
<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}">

The energy of base pairing between the anti-Shine-Dalgarno sequence in the ribosome and the ribosome binding site located upstream of the start codon in the mRNA.

**Initiator tRNA binding to the start codon**\
<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{start}">

The energy of base pairing between the three bases in the anti-codon of the initiator transfer RNA (tRNA) and the start codon in the mRNA.

**Ribosome binding site to start codon spacing**\
<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{spacing}">

There is an optimal spacing between the start codon and the ribosome binding site. Based on experimental results, a penalty is fit.

**mRNA unfolding**\
<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA}">

The energy required to unfold any structure that is initially present in the mRNA on its own in order to allow the ribosome to bind.

**Standby site energy**\
<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{standby}">

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}">, <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}">

We can combine these to calculate the total free energy change of ribosome binding to a given start codon:

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{total} = \Delta G_{mRNA:rRNA} + \Delta G_{start\:codon} + \Delta G_{spacing} - \Delta G_{standby\:site} - \Delta G_{mRNA}">

Then we can fit an effective temperature and 

<img src="https://render.githubusercontent.com/render/math?math=expression = log(K)e^{-\Beta \Delta G_{total}}">


log(K)*e^(-β( )  

Although this model should apply for any bacterial species, OSTIR is specifically parameterized based on experiments with _E. coli_.

If we use OSTIR to calculate (MG1655) (not all of which is expressed as mRNA)

# References

Salis HM, Mirsky EA, Voigt CA. (2009) Automated Design of Synthetic Ribosome Binding Sites to Control Protein Expression. *Nat. Biotechnol.* **27**:946–950. https://doi.org/10.1038/nbt.1568.