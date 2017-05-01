Capstone project proposal

Lay summary: When DNA is translated into functional protein processes occur in the nucleus of the cell to ensure that specific components of the gene, termed “exons”, exit the nucleus, while other components of the gene, termed “introns”, remain in the nucleus. As a self-contained molecule, the “instructions” to denote the boundary between an intron and an exon are within the gene itself. While the boundaries can be identified experimentally, recently machine-learning algorithms have been utilized to predict boundaries computationally. This capstone project seeks to replicate previous work identifying splice boundaries in humans and non-human primates. I then seek to extend the previous work into organisms with varying degrees of relatedness to humans, testing whether the machine-learning algorithm is universal among sequenced organisms, and if not, whether a biological explanation can be identified for its failure.

Outline:

I.	Background & Introduction
a.	Central Dogma of Molecular Biology
i.	DNA contains all of our genes
ii.	DNA is transcribed to RNA
1.	Pre-mRNA is in the nucleus. It is RNA instead of DNA but the gene still has the introns
2.	mRNA exits the nucleus. Introns are removed, and extra processing occurs at the head and tail of the RNA molecule
iii.	RNA is translated into proteins outside of the nucleus
iv.	During the process of DNA -> RNA -> Protein, introns are spliced out of RNA, and RNA can be alternatively spliced such that two proteins from the “same gene” may have different exons; this is likely due to environmental influence
b.	How splicing happens
i.	A spliceosome, which is composed of many small complexes called snRNPs (small nuclear ribonucleoprotein particles; complexes of snRNAs and proteins) causes the intron to loop out of the pre-mRNA 
ii.	The intron is excised, and the exons are spliced together
iii.	The mature mRNA exits the cytoplasm
iv.	Questions/unknowns: 
1.	Does the composition of snRNPs vary across species? Do the snRNAs within the snRNP complement the splice site?
c.	How we know where splice sites are
i.	Experimentally:
1.	Sequence a genome (DNA)
2.	Sequence all expressed genes (mRNA)
3.	Compare expressed genes with DNA and see where there are gaps. It can be inferred that these are introns
ii.	Research
1.	Well characterized (model) organisms have well characterized genomes and expressed genes
2.	Online tools like ensembl and NCBI align “final” gene sequences (ie mature mRNA) against sequenced genomes; 
iii.	Machine learning (to be filled in more later)
1.	Develop training dataset from (i) or (ii)
2.	Test data set
3.	Refine algorithm
d.	What we don’t know
i.	All eukaryotic organisms (organisms with a defined nucleus) have introns and utilize splicing/alternative splicing)
ii.	Splice junctions are conserved—but not completely—across some taxa
1.	74% of constitutive sites are conserved between mice and humans
iii.	What components of the spliceosome or splice junctions vary among organisms to contribute to changes in splice junctions
II.	Proposed research
a.	Use existing dataset (link ref) to develop machine learning algorithm
b.	Use cross-validation techniques to test algorithm
c.	Fetch gene sequences from well described model organisms (ie mouse, zebrafish, yeast, fruit fly, roundworm, etc.), format data and run algorithm on these organisms
d.	Compare machine learning outcome with known (experimental) splice junctions. 
e.	Determine if there are any systematic failures of the algorithm
f.	Attempt to correlate algorithm changes with genetic (evolutionary) distance
III.	Results
IV.	Discussion
