# Globin Atlas — reading one human transcript, and what a single letter does

Globin Atlas takes the real human HBB transcript and walks it from nucleotide to protein in the browser, then asks what one nucleotide change does to the result.

## The sequence

`NM_000518.5` — *Homo sapiens* hemoglobin subunit beta (HBB), mRNA, from NCBI RefSeq, embedded verbatim in the page: 628 nucleotides, UTRs included. I checked the embedded copy against NCBI's own record for that accession (efetch, 21 December 2026) and the two are identical character for character, 628 nt both.

## What it computes, and how

- **Reading frame, found rather than assumed.** The page locates the coding region in the transcript instead of being told where it is, then translates codon by codon to the 147-residue precursor: the 146-residue mature chain plus the initiator methionine that is removed after translation.
- **Mass.** The sum of residue masses plus one water.
- **Isoelectric point.** Bisection on the Henderson-Hasselbalch charge sum until it crosses zero: Z(pH) = sum of the charges of the N-terminus, C-terminus, D, E, C, Y, H, K and R.
- **Hydropathy.** Kyte-Doolittle values averaged over a sliding window; GRAVY is the same scale averaged over the whole chain. Positive is hydrophobic.
- **Variants.** Change a nucleotide and the page re-runs the translation and all of the above, so the effect of a single letter on the protein is shown rather than described.

## Limits, as the page states them

This is sequence arithmetic, not a structural or clinical prediction. It does not model folding, tetramer assembly, oxygen affinity, polymerisation or any disease mechanism, and it says nothing about whether a variant is pathogenic. Masses and pKa values are standard textbook constants, so pI shifts by a few hundredths depending on the set used. One caveat about numbering: clinical genetics counts from the mature chain (Glu6), while the translated precursor here counts the initiator methionine (Glu7); the preset variants handle that mapping, the sliders do not. And it is a single-transcript model: one RefSeq record, one isoform, no post-translational modification beyond the initiator methionine, no cofactors, no quaternary structure, and no UTR regulation, even though the UTRs are part of the sequence shown.

Built for GenomeX.

Live: https://engpotter1.github.io/globin-atlas/

`index.html` is the whole application, a single self-contained file with the fonts embedded as base64 woff2 and no runtime fetches.
