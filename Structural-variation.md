Sim-it can simulate 7 types of structural variation (SV) into a fasta file. SVs can be randomly generated or their breakpoints can be defined in an external variant file.

#### 1. Supported Structural Variation

Sim-it supports Deletions, Insertions, Inversions, Duplications, Chromosomal Translocations, Inverted duplications and Complex substitutions.

#### 2. Variant file input

There are 6 fields in the variant file, the first 4 are essential.

#CHR &nbsp;&nbsp; POS &nbsp;&nbsp; SVLENGTH &nbsp;&nbsp; TYPE &nbsp;&nbsp; VARHAP &nbsp;&nbsp; SEQ

**CHR** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Chromosome (when the reference fasta file is not GRCh38 or hg19, use the id in the fasta file for each contig)<br>
**POS** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Start position of the SV.<br>
**SVLENGTH** &nbsp;&nbsp;: Length of the SV.<br>
**TYPE** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;: Type of the SV (DEL, INS, INV, DUP, CSUB, IDUP, TRA).<br>
**VARHAP** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;: Genotype of the SV (0/1, 1/0, 1/1)<br>
**SEQ** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;: This can be used with INS, DUP and IDUP. The inserted sequence will be from the given coordinates of the reference (chrom,startpos-endpos).<br><br>

Below you can find an example for each type of SV:

##### 2.1. Deletions (DEL)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1&#9;1543&#9;345&#9;DEL&#9;1/1
</pre>

##### 2.2.a Insertions (INS)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1 &#9;52&#9;30&#9;INS&#9;0/1&#9;5,822152-822182
</pre>

##### 2.2.b Insertions (INS) with foreign sequence
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1 &#9;52&#9;30&#9;INS&#9;0/1&#9;foreign_sequence1*
*Must be the header id of the sequence in the 'foreign sequences' file.
</pre>

##### 2.3. Inversions (INV)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1&#9;78543&#9;45&#9;INV&#9;0/1
</pre>

##### 2.4. Duplications (DUP)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1&#9;45200&#9;63x12&#9;DUP&#9;1/1&#9;4,64641508-64641570
</pre>

##### 2.5. Complex substitutions (CSUB)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1 &#9;640638&#9;147&#9;DUP&#9;1/0
</pre>

##### 2.6. Inverted duplications (IDUP)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1&#9;640638&#9;120&#9;IDUP&#9;1/1&#9;6,81110355-81110475
</pre>

##### 2.7. Chromosomal translocations (TRA)
<pre>
#CHR&#9;POS&#9;SVLENGTH&#9;TYPE&#9;VARHAP&#9;SEQ
1:3&#9;.&#9;35482400&#9;TRA&#9;0/1
</pre>