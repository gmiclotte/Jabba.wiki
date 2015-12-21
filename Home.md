Jabba: Hybrid Error Correction for Long Sequencing Reads
=====

Jabba is a hybrid error correction tool to correct third generation (PacBio / ONT) sequencing data, using second generation (Illumina) data.

Input
=====
Jabba takes as input a concatenated de Bruijn graph and a set of sequences:
- the de Bruijn graph should appear in fasta format with 1 entry per node, the meta information should be in the format:  
\>NODE	\<node number\>	\<size of node\>	\<number of in edges\>	\<in edges represented by node number of origin, separated by tabs\>	\<number of out edges\>	\<out edges represented by node number of target, separated by tabs\>  
- the set of sequences should be in fasta or fastq format. These sequences will be corrected (e.g. PacBio reads). The corrections will be written to a file Jabba-\<input filename\>.fasta.

The output is a file with corrections of the long reads.


de Bruijn graph
===============
To build a de Bruijn graph from sequencing reads, one can use [brownie](http://bioinformatics.intec.ugent.be/brownie), or any other suitable tool. Errors in the de Bruijn graph have to be corrected and linear paths concatenated. Correction can be achieved either by using corrected second generation data to build the graph or by directly correcting the graph, or preferably a combination of the two. For read correction of the second generation data one can use [brownie](http://bioinformatics.intec.ugent.be/brownie) or [Karect](http://aminallam.github.io/karect/). This read correction should be performed with a small k-mer size, after which a larger k-mer size can be used

brownie will concatenate linear nodes and can output the graph in the desired graph format.  
To build a graph with brownie from a fastq file short_reads.fastq containing short reads:  
>./brownie -p brownie_data -k 75 -g \<genome_size\> -fastq short_reads.fastq --graph  

To build a graph with brownie from a fasta file genome.fasta containing a reference genome (in this case the graph is not corrected):  
>./brownie brownie_data -k 75 -fasta genome.fasta --perfectgraph  

In both cases the graph file DBGraph.fasta will be produced.

Installation
============
At the moment Jabba is available for Linux. It requires CMake 2.6 and GCC 4.7.
Jabba can be compiled as follows:
>mkdir -p build  
>cd build  
>cmake ../  
>make
>cd ..  
>mkdir -p bin  
>cp -b ./build/src/Jabba ./bin/Jabba  

Usage
=====
>Jabba [options] [file_options] file1 [[file_options] file2]...  
[options]  
  -h	--help		display help page  
  -i	--info		display information page  
 [options arg]  
  -l	--length	minimal seed size [default = 20]  
  -k	--dbgk		de Bruijn graph k-mer size  
  -e	--essak		sparseness factor of the essa [default = 1]  
  -t	--threads	number of threads [default = available cores]  
  -p	--passes	maximal number of passes per read [default = 2]  
  -s	--short		short output mode  
 [file_options file_name]  
  -o	--output	output directory [default = Jabba_output]  
  -q	--fastq		fastq input files  
  -a	--fasta		fasta input files  
  -g	--graph		graph input file [default = DBGraph.fasta]  

examples:  
>./Jabba --dbgk 31 --graph DBGraph.txt --short -fastq reads.fastq  
./Jabba -o Jabba -l 20 -k 31 -p 2 -e 12 -g DBGraph.txt -s -q reads1.fastq reads2.fastq -a reads3.fasta  