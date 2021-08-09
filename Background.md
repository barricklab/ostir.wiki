## Gene Expression in Bacteria

Gene expression in bacteria begins with an RNA polymerase transcribing portions of the genome from DNA into RNA. For messenger RNAs (mRNAs) that encode proteins, a ribosome then binds to a start codon and translates its nucleotide sequence into an amino acid sequence until it encounters a stop codon and terminates. Because the pool of ribosomes in a cell is limited, start codons on different mRNAs compete for ribosome binding. This makes the rate of translation initiation at a gene's start codon an important determinant of how much protein it will produce relative to other genes.

## Thermodynamic Model of Translation Initiation

**OSTIR uses a thermodynamic model developed by Salis et al. (2009) to predict the relative rate of translation initiation from different start codons in bacterial mRNAs.** This model assumes that the rate of translation initiation is determined by the free energy change upon binding of the ribosome to utilize a given start codon in an mRNA sequence. This energy is broken down into several different components that can be calculated using mRNA folding/interaction energies or derived from experiments. OSTIR uses the open source [ViennaRNA package](https://github.com/ViennaRNA/ViennaRNA) for the necessary RNA secondary structure energy calculations (Lorenz et al. 2011). 

The five energy components are:

### 1. Ribosome binding to the mRNA
The <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA:rRNA}"> term is the energy of base pairing between the anti-Shine-Dalgarno sequence in the ribosome and the ribosome binding site located upstream of the start codon in the mRNA. The anti-Shine-Dalgarno sequence consists of the nine RNA bases located at the 3&prime; end of the 16S rRNA subunit. This energy is calculated as the minimum free energy found for these nine bases pairing to the mRNA sequence.

<p align="center"><img src="https://github.com/barricklab/ostir/blob/master/img/deltaG_mRNA_rRNA.png" width="600"></p>

### 2. Start codon binding to the initiator tRNA
The <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{start\,codon}"> term is the energy of base pairing between the three bases in the anti-codon of the initiator transfer RNA (tRNA) and the start codon in the mRNA.

<p align="center"><img src="https://github.com/barricklab/ostir/blob/master/img/deltaG_start_codon.png" width="600"></p>

### 3. Spacing between the ribosome binding site and the start codon
There is an optimal spacing in the mRNA between the start codon and the ribosome binding site that supports efficient translation initiation. Deviation from this optimal spacing incurs the energy penalty <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{spacing}"> based on a quadratic model fit to experimental data for longer-than-optimal spacing and a sigmoidal model fit to experimental data for shorter-than-optimal spacing.

<p align="center"><img src="https://github.com/barricklab/ostir/blob/master/img/deltaG_spacing.png" width="600"></p>

### 4. Standby site structure
The <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{standby}"> term is the energy of any mRNA secondary structure that hides the "standby site", which consists of the four bases upstream of the ribosome binding site (RBS). The standby site is the location where the ribosome initially begins to interact with the mRNA during ribosome binding. It must be single-stranded for this interaction to occur. This energy is calculated by finding the difference between the minimum free energy of the mRNA subsequence [_start_-35, _start_+35] when the standby site subsequence [RBS-5, RBS-1] is allowed to base pair versus when it is forced to be single-stranded. Note that this RBS position is taken as the most 5&prime; base pair formed to the anti-Shine-Dalgarno sequence. (It's binding may not involve all nine of its bases).

<p align="center"><img src="https://github.com/barricklab/ostir/blob/master/img/deltaG_standby.png" width="550"></p>

### 5. mRNA structure
The <img src="https://render.githubusercontent.com/render/math?math=\Delta G_{mRNA}"> term is the energy of mRNA secondary structure that is initially present around the start codon. It must be unfolded for the ribosome to bind and translation to begin. This energy is calculated by finding the minimum free energy of the mRNA subsequence [_start_-35, _start_+35].

<p align="center"><img src="https://github.com/barricklab/ostir/blob/master/img/deltaG_mRNA.png" width="650"></p>

### Predicting the translation initiation rate

These five energies are combined to calculate the total free energy change of ribosome binding to a given start codon. The standby and mRNA structure energies are subtracted because these structures must be disrupted for translation initiation.

<img src="https://render.githubusercontent.com/render/math?math=\Delta G_{total} = \Delta G_{final} - \Delta G_{initial} = (\Delta G_{mRNA:rRNA} %2B \Delta G_{start \, codon} %2B \Delta G_{spacing} - \Delta G_{standby}) - \Delta G_{mRNA}">

\
Finally, we can predict translation initiation rates based on an equation that is derived from the standard relationship between the standard change in the Gibbs free energy of the overall ribosome binding reaction and the equilibrium constant that it predicts for binding of ribosomes to this particular start codon.

<img src="https://render.githubusercontent.com/render/math?math=Translation\:\:Initiation\:\:Rate = Ke^{-\Beta \Delta G_{total}}">

\
The proportionality constant <img src="https://render.githubusercontent.com/render/math?math=K"> and Boltzmann factor <img src="https://render.githubusercontent.com/render/math?math=\Beta"> in this equation are fit using measurements of fluorescent protein expression from plasmids constructed to have different ribosome binding site contexts as described in Salis et al. (2009). <img src="https://render.githubusercontent.com/render/math?math=K"> is proportional to the relative mRNA levels of different transcripts. (If a promoter is twice as strong, it will double.) <img src="https://render.githubusercontent.com/render/math?math=\Beta"> is the reciprocal of the universal gas constant times the effective temperature of the system <img src="https://render.githubusercontent.com/render/math?math=RT">. 

The input data and a script to fit these constants and the additional parameters in the spacing penalty model are provided in the [`calibration`](https://github.com/barricklab/ostir/tree/master/calibration) directory.

A full descripton of the thermodynamic model and some assumptions of this approach can be found in Salis (2011).

## Results for start codons of _E. coli_ genes

Although the general thermodynamic model used by OSTIR should apply for any bacterial species, it is specifically parameterized based on experiments in _Escherichia coli_.

Because OSTIR predictions are relative, it can be helpful to have a frame of reference for what value indicates a start codon with a strong ribosome binding site that is likely to drive significant gene expression in a bacterial cell versus a weak start codon that does not have appreciable activity.

The graph below shows the results of using OSTIR on the entire _E. coli_ MG1655 genome sequence ([GenBank:NC_000913.3](https://www.ncbi.nlm.nih.gov/nuccore/556503834)). For the 4,249 annotated protein coding genes, there is a peak in the predicted relative initiation rate around 1,000 and most values are in the range 100-10,000. The distribution for other start codons peaks around a value of 10 and most predicted rates are from roughly from 1 to 100. Note that there are still many potential start codons that do not begin annotated genes that are predicted to have relatively high translation initiation rates. However, they will not lead to translation if they are not in a region of the genome that is transcribed into mRNA.

<p align="center"><img src="https://github.com/barricklab/ostir/blob/master/img/Ecoli_genome_predictions.png" width="800"></p>

## References

Lorenz R, Bernhart SH, Höner Zu Siederdissen C, Tafer H, Flamm C, Stadler PF, Hofacker, IL. (2011) ViennaRNA Package 2.0. *Algorithms Mol. Biol.* **6**:26. https://doi.org/10.1186/1748-7188-6-26.

Salis HM, Mirsky EA, Voigt CA. (2009) Automated Design of Synthetic Ribosome Binding Sites to Control Protein Expression. *Nat. Biotechnol.* **27**:946–950. https://doi.org/10.1038/nbt.1568.

Salis HM. (2011) The Ribosome Binding Site Calculator. *Methods Enzymol.* **498**:19–42. https://doi.org/10.1016/B978-0-12-385120-8.00002-4.