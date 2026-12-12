# BioQuest 🧬

A beginner-friendly Python program for DNA sequence analysis. BioQuest explores nucleotide composition and performs basic sequence operations through an interactive command-line interface.

## Features

- **Sequence Length:** Calculates the length of a DNA sequence.
- **Nucleotide Composition:** Counts A, T, G and C.
- **GC and AT Content:** Calculates GC% and AT%.
- **Sequence Validation:** Checks whether the sequence contains valid DNA nucleotides (A, T, G, C).
- **Most and Least Common Nucleotide:** Identifies the most and least frequent bases.
- **Sequence Operations:** Generates the reversed sequence, complement and reverse complement.
- **RNA Conversion:** Converts DNA into an RNA sequence by replacing T with U.
- **Motif Analysis:** Searches for a user-provided motif and counts its occurrences.
- **Restriction Site Detection:** Checks for the presence of the GAATTC restriction site.
- **Start Codon Detection:** Finds the first occurrence of the ATG start codon.

## Technologies Used

- Python
- Built-in Python functions and data structures

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/lil-SaumyaVats/bioquest.git
   ```

2. Navigate to the project directory:

   ```bash
   cd bioquest
   ```

3. Run the program:

   ```bash
   python bioquest.py
   ```

4. Enter a DNA sequence when prompted.

## Example Input

```text
ATGCGATACG
```

The program displays sequence length, nucleotide counts, GC and AT percentages, sequence operations and other analysis results.

## Limitations

- Designed for single DNA sequences entered manually.
- Accepts standard DNA bases (A, T, G, C).
- Does not currently support FASTA file input or batch sequence analysis.
- The restriction site check is currently limited to GAATTC.

## About

BioQuest is a Python learning project focused on applying programming concepts to basic bioinformatics tasks.
