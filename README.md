# CRISPR-Cas9 Guide RNA Design Tool

## Overview

This project provides automated design of **guide RNA (gRNA) sequences** for CRISPR-Cas9 gene editing. Given a target DNA sequence, the tool identifies valid PAM sites and generates complete gRNA sequences optimized for synthesis.

## What is CRISPR-Cas9?

CRISPR-Cas9 is a revolutionary gene-editing technology enabling precise modifications to DNA at specific genomic locations. It consists of two key components:

- **Cas9 Protein**: A molecular "scissors" enzyme that cuts DNA at targeted locations
- **Guide RNA (gRNA)**: A synthetic RNA sequence that directs Cas9 to the exact DNA location for editing

## How It Works

The Cas9-gRNA complex operates through a simple targeting mechanism:

1. **PAM Recognition**: Cas9 searches for a **Protospacer Adjacent Motif (PAM)** with the sequence `NGG`
   - The 'N' can be any nucleotide (A, T, C, or G)
   - Cas9 specifically recognizes and binds at these sites

2. **Protospacer Extraction**: Immediately upstream of the PAM, a 20 base pair **protospacer** sequence is identified
   - This 20 bp sequence is critical for targeting specificity

3. **gRNA Assembly**: The protospacer is combined with a standard gRNA scaffold sequence:
   - Full gRNA = Protospacer (20 bp) + Scaffold (constant sequence)

4. **DNA to RNA Conversion**: The final sequence is converted from DNA to RNA by replacing all Thymine (T) with Uracil (U)

## Usage

```python
from crispr_design import design_cas9_gRNA

# Provide your target DNA sequence
target_dna = "CCCTAGATGCCTGGCTCAGAAACCTGCCAGTTTGCTGGCACGTTTTTTTCTTTTGTCTTTAGTTCTCACGTTTGTCATACTTGACAACGCTTCTTTAACCAAATATAATTGTTC"

# Generate the guide RNA
guide_rna = design_cas9_gRNA(target_dna)
print(guide_rna)  # Ready for oligo synthesis
```

## Features

- ✅ Validates input DNA sequences (A, T, C, G only)
- ✅ Automatically locates viable PAM sequences
- ✅ Extracts optimal protospacer sequences
- ✅ Generates complete synthesis-ready gRNA sequences
- ✅ Error handling for invalid inputs
- ✅ Support for FnCas12a system (optional extension)

## Input Requirements

- Input must be a valid DNA sequence containing only: `A`, `T`, `C`, `G`
- Minimum sequence length: ~44 bp (20 bp protospacer + 3 bp PAM + 20 bp upstream buffer)
- Sequence can be uppercase or lowercase (auto-converted)

## Error Handling

The tool provides clear error messages for:
- Invalid nucleotides in sequence
- No viable PAM sequences found
- Sequences too short for protospacer extraction

## Optional: FnCas12a Support

For advanced users, the tool also supports the **FnCas12a CRISPR system**, which uses a different `TTTV` PAM sequence (where V = A, C, or G). See the notebook for implementation details.

---

**Based on BioE134/234 CRISPR Project specifications**
