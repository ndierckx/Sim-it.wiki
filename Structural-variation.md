Sim-it can simulate 7 types of structural variation (SV) into a fasta file. SVs can be randomly generated or their breakpoints can be defined in an external variant file.

#### 1. Supported Structural Variation

Sim-it supports Deletions, Insertions, Inversions, Duplications, Chromosomal Translocations, Inverted duplications and Complex substitutions.

#### 2. Variant file input

There are 6 fields in the variant file, the first 4 are essential.

#CHR &nbsp;&nbsp; POS &nbsp;&nbsp; SVLENGTH &nbsp;&nbsp; TYPE &nbsp;&nbsp; VARHAP &nbsp;&nbsp; SEQ

CHR &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Chromosome (when the reference fasta file is not GRCh38 or hg19, use the id in <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; the fasta file for each contig)<br>
POS &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Start position of the SV.<br>
SVLENGTH : Length of the SV.

Below you can find an example for each type of SV:

##### 2.1. Deletions (DEL)
<pre>
#CHR     POS     SVLENGTH     TYPE     VARHAP     SEQ
1        1543    315          DEL      1
</pre>

##### 2.2. Insertions (INS)
<pre>
#CHR     POS     SVLENGTH     TYPE     VARHAP     SEQ
2        52      30           INS      0/1        5,822152-822182
</pre>

##### 2.3. Inversions (INV)
<pre>
#CHR     POS     SVLENGTH     TYPE     VARHAP     SEQ
3        78543   45           INV      0
</pre>