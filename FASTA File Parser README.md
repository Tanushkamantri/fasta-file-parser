#FASTA File Parser
By Tanushka Mantri

*A beginner Python project that reads and analyzes DNA sequences from a FASTA file using Google Colab/Python.

##What It Does:
*This script parses a .fasta or .fa file and performs two levels of analysis:

1.Per-Sequence Analysis (for every sequence in the file):

*Prints the sequence header and length
*Calculates GC content (%)
*Prints sequences with GC content above 50%
*Validates that only A, T, G, C bases are present
*Finds all positions of a given motif (default: ATG)
*Generates the reverse and reverse complement of the sequence

2.Whole-File Analysis (across all sequences):

*Finds the longest and shortest sequence
*Counts total number of sequences
*Calculates average GC content across all sequences
*Flags sequences with GC > 60% or GC < 40%

##How to Run:
*Open Google Colab
*Upload fasta_analyzer.py and run it
*When prompted, upload your .fasta or .fa file
*Results will be printed in the output cell

##Requirements:
*Google Colab (no extra libraries needed)
*A valid .fasta or .fa file
Sample FASTA Format
>Sequence_1
ATGCGTACGATCGATCG
>Sequence_2
GCTAGCTAGCTAGCTA
Files
File	Description
fasta_analyzer.py	Main analysis script
README.md	Project documentation

##Skills Practiced:
*File parsing in Python
*Dictionary usage
*String methods and list comprehensions
*Loops and conditionals
*Bioinformatics basics (GC content, reverse complement, motif search)
