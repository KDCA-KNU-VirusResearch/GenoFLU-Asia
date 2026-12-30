# Update history

## Reference dataset v2.0 — 2026-12-30

This release updates the reference group labels. The dataset contains **160 genotype definitions** and **580 reference sequences**. GenoFLU-Asia software remains at **v1.0**. [Dataset commit 92129f7](https://github.com/KDCA-KNU-VirusResearch/GenoFLU-Asia/commit/92129f7330b1a9352982fca6c5984af4308240a5).

## Reference dataset v1.1 — 2026-12-10

- Updated all eight reference FASTA files and `genotype_key_asia.xlsx`: 147 genotype definitions and 699 reference sequences.
- Confirmed that every segment-group identifier required by the genotype definitions is present in the FASTA references, with no duplicate eight-segment constellations.
- Updated minor-to-major assignments include AS-minor48 → AS-c.1.4, AS-minor68 → AS-d.2, AS-minor79 → AS-c.2.2.3.1, and AS-minor82 → AS-c.5.1. The updated definitions also use AS-c.2.2.4 for the constellation previously provisionally labelled AS-minor93 in the update draft.
- Validation: processed 309 viruses (2,472 sequences). Of 304 viruses in the manual comparison table, 300 were assigned and agreed with manual classification after correcting two manual-table naming errors. Four remained unassigned because at least one segment had BLAST identity below 97%. Five additional input viruses were outside that comparison table.
- This update paired GenoFLU-Asia software v1.0 with reference dataset v1.1. The [Zenodo v1.0 archive](https://doi.org/10.5281/zenodo.25038343) preserves the original dataset. When citing this update, include the dataset version, date and Git commit used.

## Reference database update — 2026-10-06

- Replaced the eight reference FASTA files and `genotype_key_asia.xlsx` with the supplied October 2026 dataset.
- The supplied database contains 126 genotype definitions and 562 reference sequences. All segment-group identifiers match between the workbook and FASTA files.
- All 10 bundled example viruses were assigned successfully.
- Software version remains v1.0; this is a reference database update.

## Software v1.0 and reference dataset v1.0

The [Zenodo archive](https://doi.org/10.5281/zenodo.25038343) preserves GenoFLU-Asia software v1.0 and the original reference dataset v1.0.

- Genotype names and eight-segment combinations are provided in `dependencies/genotype_key_asia.xlsx`.
- Reference sequences and genotype definitions will be updated as additional viruses are reported.
- A minor genotype becomes major when its cumulative number of viruses reaches three or more, including detections in subsequent years.
- (Viruses reported later may receive later genotype numbers even if their collection dates are earlier.)

## Future genotype update documents

Each genotype update will include a version and release date, a summary of reference changes, and a record of renamed or reclassified genotypes. For minor-to-major changes, the document will list the previous minor name, the new major name, the reason for the change, and the affected eight-segment combination. This will allow users to relate results produced with different database versions.

Minor-to-major changes are recorded in the dated updates above.
