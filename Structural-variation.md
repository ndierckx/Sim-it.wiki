Sim-it can simulate 7 types of structural variation (SV) into a fasta file. SVs can be randomly generated or their breakpoints can be defined in an external variant file.

#### 1. Supported Structural Variation

Sim-it supports Deletions, Insertions, Inversions, Duplications, Chromosomal Translocations, Inverted duplications and Complex substitutions.

#### 2. Variant file input

There are 6 fields in the variant file, the first 4 are essential.

#CHR &nbsp;&nbsp; POS &nbsp;&nbsp; SVLENGTH &nbsp;&nbsp; TYPE &nbsp;&nbsp; VARHAP &nbsp;&nbsp; SEQ

CHR &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Chromosome (when the reference fasta file is not GRCh38, use the id in the fasta file for each contig)<br>
POS &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Start position of the SV.<br>
SVLENGTH : Length of the SV.

Below you can find an example for each type of SV:

##### 2.1. Deletions (DEL)

