### What makes people give moral concern to an AI system, and does moral concern follow welfare?

The repository holds the files of a systematic review and meta-analysis by Jason Hung. The review asks which features of artificial intelligence (AI) systems raise the moral concern people give to AI systems, and whether moral concern follows welfare.

Release 1, dated 26 December 2026, holds the protocol and the search strings. Release 2, dated 26 December 2026, adds the instructions to the language models for title and abstract screening, the exact model versions and the settings, and updates the protocol. Section 4 of the protocol of release 2 lists every change. The review is not registered in any registry. Dated releases of the repository fix the plan of the review at five points, and Table 1 of the protocol lists the five points.

### Files in release 2

| File or folder | Content |
|---|---|
| [protocol/protocol_release_2.pdf](protocol/protocol_release_2.pdf) | The current protocol as a PDF file |
| [protocol/protocol_release_2.docx](protocol/protocol_release_2.docx) | The current protocol as a Word file, with the same text |
| [protocol/protocol_release_2.md](protocol/protocol_release_2.md) | The current protocol as a plain text file, with the same text |
| [protocol/protocol_release_1.pdf](protocol/protocol_release_1.pdf) | The protocol of release 1, unchanged, also kept as [docx](protocol/protocol_release_1.docx) and [md](protocol/protocol_release_1.md) |
| [screening_prompts/models_and_settings.md](screening_prompts/models_and_settings.md) | The models, the versions and the settings for both rounds of screening |
| [screening_prompts/round_1](screening_prompts/round_1) | The instructions, the record form, the answer format and the full requests of round 1 |
| [screening_prompts/round_2](screening_prompts/round_2) | The instructions, the record form, the answer format and the full requests of round 2 |
| [search_strings](search_strings) | The exact search text for every source, search version 3.1c |
| [search_strings/term_blocks.csv](search_strings/term_blocks.csv) | The terms of the four blocks A, B1, B2 and C |
| [search_strings/japanese_terms.csv](search_strings/japanese_terms.csv) | The Japanese terms of the CiNii Research search, with the English meaning |

### Search strings by source

The formula of search version 3.1c is A AND (B1 OR (B2 AND C)). Block A holds AI terms, block B1 holds moral-status terms, block B2 holds moral-wrongness terms and block C holds study-design terms. Several sources limit the length of a search, so the formula ran in several searches there. The column of records counts the records which entered the set from each source before the removal of duplicates across sources.

| Source | File | Searches | Date in December 2026 | Records |
|---|---|---|---|---|
| ScienceDirect | [01_sciencedirect.txt](search_strings/01_sciencedirect.txt) | 25 | 11 | 1,494 |
| ACM Digital Library | [02_acm_digital_library.txt](search_strings/02_acm_digital_library.txt) | 7 | 11 | 1,403 |
| PubMed | [03_pubmed.txt](search_strings/03_pubmed.txt) | 1 | 11 | 2,255 |
| Europe PMC | [04_europe_pmc.txt](search_strings/04_europe_pmc.txt) | 1 | 11 | 1,142 |
| Semantic Scholar | [05_semantic_scholar.txt](search_strings/05_semantic_scholar.txt) | 6 | 11 | 7,044 |
| dblp | [06_dblp.txt](search_strings/06_dblp.txt) | 1 | 11 | 236 |
| SpringerLink | [07_springerlink.txt](search_strings/07_springerlink.txt) | 4 | 11 | 116 |
| ERIC | [08_eric.txt](search_strings/08_eric.txt) | 2 | 11 | 58 |
| Wiley Online Library | [09_wiley_online_library.txt](search_strings/09_wiley_online_library.txt) | 7 | 12 | 816 |
| EBSCOhost | [10_ebscohost.txt](search_strings/10_ebscohost.txt) | 2 | 11 | 1,767 |
| OpenAlex | [11_openalex.txt](search_strings/11_openalex.txt) | 2 | 12 | 6,410 |
| Lens | [12_lens.txt](search_strings/12_lens.txt) | 7 | 12 | 4,049 |
| arXiv | [13_arxiv.txt](search_strings/13_arxiv.txt) | 1 | 12 to 13 | 285 |
| SHARE | [14_share.txt](search_strings/14_share.txt) | 6 | 13 | 121 |
| CiNii Research | [15_cinii_research.txt](search_strings/15_cinii_research.txt) | 22 | 13 | 266 |
| J-STAGE | [16_jstage.txt](search_strings/16_jstage.txt) | 7 | 14 | 45 |
| OATD | [17_oatd.txt](search_strings/17_oatd.txt) | 60 | 14 to 15 | 220 |
| NDLTD | [18_ndltd.txt](search_strings/18_ndltd.txt) | 18 | 15 | 185 |

For dblp and arXiv, a program applied the formula to a local copy of the metadata, so no search text was sent to a website. The OATD pieces 50 and 51 ran as eight smaller pieces, listed in [17b_oatd_pieces_50_and_51.txt](search_strings/17b_oatd_pieces_50_and_51.txt).

### Not in release 2

Release 2 holds no records from the databases, no abstracts, no screening decisions and no labels of the author. The prompts, the model versions and the settings for full-text screening, data extraction and the coding of feature cards follow in a later release, before the first run of each task. Section 21 of the protocol of release 2 lists the points which are still open.

### Licence

The repository carries the MIT licence in the file [LICENSE](LICENSE). The licence of the later data files is an open point in section 21 of the protocol of release 2.
