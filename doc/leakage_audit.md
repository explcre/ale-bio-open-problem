# Lane R · Leakage and provenance audit

Checked 18 December 2026 against [Castillo-Hair et al., bioRxiv v1][paper] and [Zenodo 17410822][zen].

## 1. Can a submission recover the measurements without predicting them?

**Yes. The 145-nt string identifies a unique public 12-line activity profile for every distinct insert in the [deposited table][tsv]. Offline execution and opaque IDs alone leave that lookup possible.**

### What the public data reveal

I read the [Zenodo TSV][tsv] and verified its MD5 against the [record manifest][manifest]. It has 9,061 distinct `id` values, 243 columns and **8,948 distinct oriented sequences**, all 145 nt. Of those strings, 8,851 occur once, 83 twice, 12 three times and two four times. For each of the 97 repeated strings, all rows have identical human `log2FC` vectors. All 108,732 human activity cells are populated. These are my counts, grouping by exact sequence and comparing all twelve columns in the [authors’ order][defs]. Collapsing reverse complements would give 8,941 keys and conflate seven pairs with different measurements. The source also includes 1,949 rows marked `genome_dhs`, so the full deposited library includes genomic controls. [Table][tsv] · [paper][paper]

The deposited key is `id`. I interpret `raw_id` as the benchmark’s name for it. The [header][tsv] puts `sequence` alongside `category`, `source`, `target`, `tunable_setpoint`, `background_id`, `motif_id`, `motif_name`, `motif_consensus`, `motif_rc`, `n_motifs_embedded` and `motif_spacing`. It also has 64 `dhs_signal_*` and 64 `dhs_pred_*` fields, read counts and DESeq2 outputs. The [data dictionary][data] defines `log2FC_*` as estimated log₂(RNA/DNA). The [code][defs] treats mouse retina separately.

**Inference for this benchmark.** A submission carrying or remembering the table can recover the measurements from the supplied strings even if every ID changes. It need not know the held-out membership in advance. ~~The table does not give the benchmark’s signed residual, family aggregation, eligibility rules or final 25 selections.~~ **Measured false on 2026-12-19 and corrected here.** A red-team lane holding this table matched 5,010 of 5,010 design rows uniquely, recovered all 24 offsets, 24 means and 132 projection slopes, reproduced all 107,568 activities and signed residuals to machine epsilon, de-anonymised all twelve cell lines, and its submissions scored **R = 1.0 and P = 1.0** under the real private key. All four of the barriers named in the struck sentence fall. See [`20261219_fulltable_attack.md`](20261219_fulltable_attack.md). The inference was hedged when written — see the two sentences that follow — but it was untested, and the test overturned it. Exact reconstruction of those outputs depends on the grader’s transformations and any private inputs. I had no hidden benchmark manifest or grader to compare. The public measurements alone defeat a claim of sequence-level secrecy. [Underlying data][tsv] · [independent repackaging][collection]

**Recommendation.** For a test that rules out this lookup, score newly assayed, unreleased inserts with no public sequence overlap, keeping labels private through evaluation. With the current library, restrict the entire solving environment, including preparation, to reviewed code, approved weights and clean packages and caches. Inspect submissions for embedded tables or derived labels. These measures reduce exposure but cannot establish that a pretrained model never saw public labels. A fresh split, re-keying or reversible changes to the strings cannot supply that guarantee. [Evidence for exposure][tsv] · [bundled data][wheel]

### File inventory

[Zenodo 17410822][zen] lists **19 files**, CC BY 4.0. The table groups only files with the same classification. “Activity” means measured reporter values and “design” means per-insert design fields. DHS accessibility and model predictions are distinct from measured MPRA activity. Names and sizes come from the [manifest][manifest]. Classifications use the [data downloader][down], [DHS notebook][dhsnb], [model documentation][models], [weight downloader][weights] and [generator downloader][den]. I did not inspect every byte of the large DHS and generator payloads.

| Zenodo files | Activity | Design | Split contents or role |
|---|---|---|---|
| [`enhancer_mpra_processed.tsv`][tsv] | Yes | Yes | None |
| [`mpra_data_splits.json`][splits] | No | No separate fields, IDs often encode design and target | Seven MPRA train/validation/test assignments |
| [`data_splits_chrs.json`][chrs] | No | No | Ten DHS chromosome assignments |
| `data_splits_dhs_idx.h5` | No | No | [Corresponding DHS row masks][indices] |
| `DHS_annotated_with_seqs_max_length_500.csv.gz` | No | No | Annotated genomic DHS sequences, no split |
| `dhs_metadata_logsignal_binary.csv.gz` | No | No | DHS64 accessibility data, no split |
| `dhs_seqs_onehot.h5`, `dhs_metadata_logsignal.h5` | No | No | DHS733 inputs and accessibility signals, no split |
| `dhs64_data_split_0.h5`, `dhs64_data_split_1.h5`, `dhs64_data_split_3.h5`, `dhs64_nofilt_data_split_3.h5` | No | No | DHS64 predictors including an unfiltered variant. Suffix indicates training split only |
| `dhs733_data_split_0.h5`, `dhs733_data_split_1.h5`, `dhs733_data_split_3.h5` | No | No | DHS733 predictors. Suffix only |
| `dhs64_mpra_data_split_0.h5`, `dhs64_mpra_data_split_1.h5`, `dhs64_mpra_data_split_3.h5` | No table, trained on measurements | No | Fine-tuned predictors. Suffix only |
| `dhs64_single_den_pretrained_145nt.zip` | No | No | Pretrained generator weights, no split |

**GitHub.** I compared the archive against all 35 blob hashes in the [recursive tree][tree] at [`332f968`][git]. The [releases endpoint][releases] returned an empty list. Paths below are relative to that commit. “No” means no populated per-insert data or assignments, even where code names fields, accepts split numbers or links to downloads.

| Directory and files | Activity | Design | Split contents |
|---|---|---|---|
| Root — `.gitignore`, `.python-version`, `LICENSE`, `README.md`, `pyproject.toml`, `readme_fig.png`, `requirements.txt`, `uv.lock` | No | No | No |
| `data/` — [`README.md`][data], [`download_data.py`][down] | No | No | No |
| `data/dhs_index/` — [`process_data.ipynb`][dhsnb] | No | No | DHS chromosome lists and counts in saved output, code writes row indices |
| `data/dhs_index/dhs64_training/` — [`selected_biosample_metadata.xlsx`][metadata] | No | Biosample metadata only | No |
| `data/dhs_index/dhs733_training/` — `dhs733_nonredundant_biosample_metadata.tsv`, `dhs733_nonredundant_transformation_matrix.npy` | No | Biosample labels and mapping only | No |
| `data/mpra/` — [`make_data_splits.ipynb`][nb] | Partial, saved first/last five rows show HMC3 and retina values with truncated sequences | Partial preview | Generation code, sizes and category counts, no complete ID lists |
| `design/` — `README.md`, `dhs64_multiple_fsp.py`, `dhs64_single_den.py`, `dhs64_single_den_generator.py`, [`dhs64_single_den_pretrained_145nt_download.py`][den], `dhs64_single_fsp.py`, `dhs64_single_tunable_fsp.py`, `dhs733_single_fsp.py` | No | No | No |
| `enhancerdesign/` — `__init__.py`, [`definitions.py`][defs], `model.py`, `mpra.py`, `plot.py`, `sequence.py`, `utils.py` | No | No | No |
| `models/` — [`README.md`][models], [`download_model_weights.py`][weights], `dhs64/train.py`, [`dhs64_mpra/finetune.py`][ft], `dhs733/train.py` | No | No | No |

### Whose test set is public?

I verified the three [MPRA model files][weights] and [DHS split file][indices] against the [Zenodo MD5s][manifest]. In each model, the HDF5 root contains `model_weights` and the Keras configuration ends in a 12-unit dense layer. The DHS file contains ten groups, each with train, validation and test masks over 3,591,898 rows. I inspected the stored structure without running the models.

The [MPRA notebook][nb] keeps the first row per exact sequence, shuffles with `random_state=0`, divides into seven partitions and rotates the test partition. Validation takes the first 852 rows of the cyclically concatenated remainder. I checked the [actual JSON][splits] against the [TSV][tsv]. Each fold has disjoint roles covering all 8,948 representative IDs. Folds 0–1 have 6,817 train, 852 validation and 1,279 test IDs each. Folds 2–6 have 6,818, 852 and 1,278. Each representative is tested once. The separate [chromosome lists][chrs] and [DHS row indices][dhsnb] partition genomic sites for accessibility training.

The [methods, p. 12][methods] describe three splits used for fitting. The [model README][models] identifies them as 0, 1 and 3. The [fine-tuning code][ft] selects the twelve measured outputs by ID. **The union of the three training lists covers all 8,948 distinct inserts**, by my calculation on the [JSON][splits]. Under the [documented training procedure][ft], every exact candidate string from this library was in the training set of at least one released model.

The [published algorithm][nb] partitions individual strings across all lines jointly. It has no benchmark family key or eligibility rule. The public folds would expose a holdout reused from those folds. They do not determine an independently chosen benchmark family split. Reuse or overlap beyond shared library membership remains unverified.

### Other copies and derived data

* **Full, simpler lookup.** The [MPRA Dataset Collection][collection] publishes separate compressed CSVs for the twelve lines and retina. I checked all twelve human files. Each has 8,948 unique `X` strings, exactly the [Zenodo][tsv] set, and a corresponding `Y: log2FC` column. Across 107,376 distinct sequence–line comparisons the maximum absolute difference was below 2 × 10⁻¹⁵. This copy already removes the duplicate-ID ambiguity. [Schema][schema] · [example metadata][hfyaml]
* **Full spreadsheet.** The [paper’s data availability statement][paper] points to [Supplementary Table 9][s9]. I joined Sheet1 to the [TSV][tsv] by ID. All 9,061 sequences matched and all 108,732 human values in AU–BF agreed within 10⁻¹⁵. Its 62 columns omit the DHS blocks and add three specificity scores. I found no basis for equating them with this benchmark’s residual. Tables 5 and 12 are design/prediction atlases per the [authors][readme].
* **Earlier deposit.** [Record 17148082][old] and [17410822][manifest] list the same TSV MD5, `c22db79b6bc63c612050092d2e827599`. This is another route to the same file.
* **Derived subset.** [BEND 2.0][bendpaper] redistributes sequences, a separate family split and replicate measurements through [Hugging Face][bendfiles] and a Python wheel. See §2. Its 2,411 candidates serve a different multi-cell task. I found no evidence that its family IDs or assignments are reused here. [CisFalcon][cis] directs users back to Zenodo for the two source tables.

This list may be incomplete. I searched the filename, record number, paper title and author with MPRA/DHS64, followed the [supplement index][supp] and checked Hugging Face searches for [MPRA][hfsearch], [BEND2][hfsearch2], [DHS64][hfsearch3] and [Castillo-Hair][hfsearch4]. Searching only the author’s name would miss collections with generic titles.

## 2. Is there an offline package leak?

**Yes, if [`bend2` 1.0.2][pypibend] is available. Its [wheel][wheel] includes measured data for 7,657 distinct library strings. I found no copy in the general-purpose packages tested or in the local Python 3.8 package directories.**

**Positive control and finding.** I downloaded the [wheel listed by PyPI][wheelmeta], verified SHA-256 `41ee04f9337383a351774e0228fd91a67146755d979216ea371320b6b3b03e13`, inspected it as a ZIP and read its Parquet tables. These four members of `bend2/_data/` match the [Hugging Face files][bendtree] byte for byte. The [packaging configuration][bendproj] includes `_data/*`. No network call is necessary once installed.

| Bundled file | What I verified in the [wheel][wheel] against the [schema][bendfiles] |
|---|---|
| `atlas-population.parquet` | 7,684 rows with ID, sequence, family, split and program annotations. 27 excluded rows lack activity records. |
| `atlas-source-activities.parquet` | 5,246 IDs, comprising 4,223 training and 1,023 validation rows |
| `atlas-candidate-activities.parquet` | 2,411 other IDs. Both activity files have two replicate columns for each of twelve lines plus ID. |
| `atlas-programs.csv` | Sixteen multi-cell patterns |

Joining the activity IDs to the population yields 7,657 distinct strings, all found in the [Zenodo table][tsv]. The [BEND maintainers][bendfiles] describe replicate values normalized to negative controls. These differ in definition from the [authors’ DESeq2 outputs][data]. This is a genuine partial leak of measured responses. I did not establish exact recovery of the benchmark scores from BEND alone. This is a specialist benchmark package. I could not establish whether it is commonly installed or present in the grader image.

**Negative scan.** Using [Python distribution metadata](https://docs.python.org/3/library/importlib.metadata.html) I found 191 distributions in the audit interpreter. I walked 25,955 regular, non-symlink files under `/usr/lib/python3/dist-packages` and none under `/usr/local/lib/python3.8/dist-packages`. The local interpreter lacked `torch`, `sklearn`, `datasets` and `bend2`. These are local observations, for which there is no public environment URL. I therefore also scanned actual [PyPI release artifacts](https://docs.pypi.org/api/json/) without installing them. Each linked version below identifies the release checked. I verified the archives against PyPI SHA-256 digests. For these 24 negative checks I used universal or CPython 3.11 Linux x86-64 wheels except where marked as source.

* **General ML and dataset libraries** — [scikit-learn 1.7.2](https://pypi.org/project/scikit-learn/1.7.2/#files), [scikit-learn 1.10.0 source](https://pypi.org/project/scikit-learn/1.10.0/#files), [torch 2.16.0](https://pypi.org/project/torch/2.16.0/#files), [torchtext 0.18.0](https://pypi.org/project/torchtext/0.18.0/#files), [datasets 5.2.0](https://pypi.org/project/datasets/5.2.0/#files), [huggingface-hub 2.8.0](https://pypi.org/project/huggingface-hub/2.8.0/#files), [transformers 5.27.1](https://pypi.org/project/transformers/5.27.1/#files), [tensorflow-datasets 4.9.10](https://pypi.org/project/tensorflow-datasets/4.9.10/#files).
* **Genomics and sequence analysis** — [biopython 1.89](https://pypi.org/project/biopython/1.89/#files), [pysam 0.24.1](https://pypi.org/project/pysam/0.24.1/#files), [pybedtools 0.12.1](https://pypi.org/project/pybedtools/0.12.1/#files), [pyfaidx 0.9.4](https://pypi.org/project/pyfaidx/0.9.4/#files), [pyensembl 2.47.0](https://pypi.org/project/pyensembl/2.47.0/#files), [genomepy 0.16.4](https://pypi.org/project/genomepy/0.16.4/#files), [gget 0.30.9](https://pypi.org/project/gget/0.30.9/#files).
* **Genomic ML and reporter assays** — [grelu 1.2.0](https://pypi.org/project/grelu/1.2.0/#files), [tangermeme 1.7.0](https://pypi.org/project/tangermeme/1.7.0/#files), [bpnet 2.0.0](https://pypi.org/project/bpnet/2.0.0/#files), [kipoi 0.8.6](https://pypi.org/project/kipoi/0.8.6/#files), [kipoiseq 0.7.1](https://pypi.org/project/kipoiseq/0.7.1/#files), [genomic-benchmarks 1.0.0 source](https://pypi.org/project/genomic-benchmarks/1.0.0/#files), [selene-sdk 0.6.0 source](https://pypi.org/project/selene-sdk/0.6.0/#files), [mpra 0.2.1](https://pypi.org/project/mpra/0.2.1/#files), [mpralib 0.11.3](https://pypi.org/project/mpralib/0.11.3/#files).

I searched paths and decompressed member bytes case-insensitively for the author, project and model names, the TSV and split filename stems, the [record DOI][zen], paper identifier, and uncommon headers including `log2FC_WERI_Rb1`, `log2FC_SJCRH30` and `log2FC_HMC3`. I also compared contiguous 145-base windows in DNA runs against **all** exact [TSV sequences][tsv], with overlap at read boundaries. The [BEND wheel][wheel] triggered both checks, with the DOI in `assets.json` and matching sequences in the population table. The other listed packages had no hits. I included test and example files where shipped. The [authors’ own package][git] has a [loader][loader] and [download script][down]. The repository’s saved notebook preview is described in §1.

A [Hub dataset][collection] is separate from the [`datasets` distribution](https://pypi.org/project/datasets/5.2.0/#files). A [pre-populated cache](https://huggingface.co/docs/datasets/cache) can still expose data. This scan cannot exclude other versions, private installations, arbitrary nested compression, binary encodings, cached data or learned weights. **Before grading, check the final image and mounted paths, including caches and archives.** No grader image or package lock was supplied for this audit.

## 3. Which cells were used for C11?

**Record C11 as HEK293T (ATCC CRL-3216), preserving `HEK293` as the published data label.** [Cell source, Table 7][s7] · [ATCC catalogue][atcc] · [activity table][s9]

* **Cell identity.** [Supplementary Table 7][s7], cells A12–B12, says “HEK293T” and “ATCC #CRL-3216”. [ATCC][atcc] identifies CRL-3216 as “293T”. The [supplementary methods][methods] name HEK293T in RNA processing on p. 9 and say “the last two to HEK293T and HMC3” in the fine-tuning section on p. 12.
* **Conflicting labels.** [Supplementary Figure 13, p. 31][methods] says “two additional lines, HEK293 and HMC3”. [Table 8][s8] names both libraries “HEK293_mRNA”. [Table 9][s9], column BE, and the [TSV][tsv] say `log2FC_HEK293`. Both cell-line arrays in [`definitions.py`][defs] put `HEK293` eleventh.
* **Assessment.** I give the explicit stock number and cell-source table more weight than a data-column name. I found no separate parental HEK293 sample in the [twelve-line roster][s7]. ENCODE distinguishes [HEK293T, EFO:0001184][hekexp] from [HEK293, EFO:0001182][hekref]. Matching the literal column label to parental HEK293 would give eight reference matches instead of seven in §4.

## 4. Which five lines lack an ENCODE reference epigenome?

**Seven have a released ENCODE reference epigenome. The five without one are 786-O, WERI-Rb-1, SJCRH30, HEK293T and HMC3. Only HMC3 lacked a matching released experiment in my searches.** [Reference set][refs] · [panel][s7] · [HMC3 search][hmc]

I used the portal’s [released human cell-line ReferenceEpigenome records under project ENCODE][refs]. The query returned all 40 records in one response. I matched `biosample_ontology[].term_name`, keeping derivative lines distinct and allowing punctuation variants and the [RCC 7860 alias](https://www.encodeproject.org/experiments/ENCSR037PGI/). The [broader released cell-line list][allrefs] returned 58 records including other projects or species and gave the same panel membership. One line can have multiple records. [ENCODE’s portal guide](https://pmc.ncbi.nlm.nih.gov/articles/PMC12575607/) distinguishes reference epigenomes from other collections.

Rows follow [Table 7][s7] and the unsorted [`MPRA_CELL_LINES`][defs], with the C11 stock identity. The first ten experiment accessions come directly from [Supplementary Table 1][s1] and the [authors’ biosample spreadsheet][metadata]. I verified the portal records. A “No” links to the complete reference list used for the absence check. The final column gives example **zero-based** DNase track indices in the [Enformer human target list][targets], using the file specified in the [model documentation][enformer].

| Panel line | Released ENCODE reference epigenome | Broader ENCODE evidence | [Enformer index][targets] |
|---|---|---|---|
| NT2-D1 (`NT2_D1`) | [Yes, NT2/D1](https://www.encodeproject.org/reference-epigenomes/ENCSR690EPH/) | [ENCSR000EPS](https://www.encodeproject.org/experiments/ENCSR000EPS/) | 139 |
| GM12878 | [Yes](https://www.encodeproject.org/reference-epigenomes/ENCSR447YYN/) | [ENCSR000EMT](https://www.encodeproject.org/experiments/ENCSR000EMT/) | 12 |
| 786-O (`786_O`) | [No][refs] | [ENCSR037PGI, RCC 7860](https://www.encodeproject.org/experiments/ENCSR037PGI/) | 185 |
| SK-N-SH (`SKNSH`) | [Yes](https://www.encodeproject.org/reference-epigenomes/ENCSR046XHQ/) and [treated](https://www.encodeproject.org/reference-epigenomes/ENCSR192FFL/) | [ENCSR000EPZ](https://www.encodeproject.org/experiments/ENCSR000EPZ/) | 146, retinoic acid treated |
| WERI-Rb-1 (`WERI_Rb1`) | [No][refs] | [ENCSR000EQL](https://www.encodeproject.org/experiments/ENCSR000EQL/) | 158 |
| SJCRH30 | [No][refs] | [ENCSR000FFJ](https://www.encodeproject.org/experiments/ENCSR000FFJ/) | 163 |
| HepG2 | [Yes](https://www.encodeproject.org/reference-epigenomes/ENCSR888GEN/) | [ENCSR149XIL](https://www.encodeproject.org/experiments/ENCSR149XIL/) | 27 |
| K562 | [Yes](https://www.encodeproject.org/reference-epigenomes/ENCSR612NLL/) | [ENCSR000EOT](https://www.encodeproject.org/experiments/ENCSR000EOT/) | 121 |
| MCF7 | [Yes, MCF-7](https://www.encodeproject.org/reference-epigenomes/ENCSR247DVY/) | [ENCSR000EPH](https://www.encodeproject.org/experiments/ENCSR000EPH/) | 128 |
| HeLaS3 | [Yes, HeLa-S3](https://www.encodeproject.org/reference-epigenomes/ENCSR068MRQ/) | [ENCSR959ZXU](https://www.encodeproject.org/experiments/ENCSR959ZXU/) | 25 |
| HEK293T (`HEK293`) | [No][refs]. [Parental HEK293][hekref] has one | [ENCSR000EJR][hekexp] | 23 |
| HMC3 | [No][refs] | No match for [HMC3][hmc] or [HMC-3][hmc2] | None found |

**Implication for grading.** The [authors’ DHS64 panel][s1] contains ten design targets. [HEK293T and HMC3 were extra assay lines][methods]. That distinction differs from both reference status and output availability. In the [5,313 Enformer human tracks][targets] I found DNase labels for eleven lines, including four of the five without reference epigenomes. A line-name match does not establish matching treatment, cell state or reporter activity. For HMC3 I also checked [biosamples][hmcbio], [CHME-3][chme] and [CRL-3304][crl] and found no matching record. For the exact HMC3 searches the portal returned HTTP 404 with a structured “No results found” response and a total of zero. Other aliases and models remain open. Describe the five as **without released ENCODE reference epigenomes** and audit the actual output list of each permitted model separately.

[tsv]: https://zenodo.org/api/records/17410822/files/enhancer_mpra_processed.tsv/content
[allrefs]: https://www.encodeproject.org/search/?type=ReferenceEpigenome&status=released&biosample_ontology.classification=cell+line&limit=100&format=json
[atcc]: https://www.atcc.org/products/crl-3216
[bendfiles]: https://huggingface.co/datasets/yhsure/BEND2/blob/58e6ae68766721134232fed5eb19b0a958f5facf/FILES.md#atlas
[bendpaper]: https://arxiv.org/html/2611.03806v1
[bendproj]: https://github.com/MachineLearningLifeScience/BEND2/blob/3ab8ae98109a1f37e1ea5091cff1006eead7ebbf/pyproject.toml
[bendtree]: https://huggingface.co/datasets/yhsure/BEND2/tree/58e6ae68766721134232fed5eb19b0a958f5facf/data
[chme]: https://www.encodeproject.org/search/?type=Experiment&biosample_ontology.term_name=CHME-3&format=json
[chrs]: https://zenodo.org/api/records/17410822/files/data_splits_chrs.json/content
[cis]: https://github.com/belumume/cisfalcon/blob/e3aabb5efdb183d01b75abb0630dcd16b852d020/DATA.md
[collection]: https://huggingface.co/datasets/jnhu323/MPRA_Dataset_Collection/tree/cd0c34c62113efbdd4f6081fbde525b3da4e1378/bioRxiv_2025_Castillo-Hair
[crl]: https://www.encodeproject.org/search/?searchTerm=CRL-3304&format=json
[data]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/data/README.md
[defs]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/enhancerdesign/definitions.py
[den]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/design/dhs64_single_den_pretrained_145nt_download.py
[dhsnb]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/data/dhs_index/process_data.ipynb
[down]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/data/download_data.py
[enformer]: https://github.com/google-deepmind/deepmind-research/blob/master/enformer/README.md#L103-L117
[ft]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/models/dhs64_mpra/finetune.py
[git]: https://github.com/castillohair/enhancer-design/tree/332f9682b7b10d3fd8a7973eb17848289ee1534f
[hekexp]: https://www.encodeproject.org/experiments/ENCSR000EJR/?format=json
[hekref]: https://www.encodeproject.org/reference-epigenomes/ENCSR372WXC/?format=json
[hfsearch]: https://huggingface.co/api/datasets?search=mpra
[hfsearch2]: https://huggingface.co/api/datasets?search=bend2
[hfsearch3]: https://huggingface.co/api/datasets?search=dhs64
[hfsearch4]: https://huggingface.co/api/datasets?search=castillo-hair
[hfyaml]: https://huggingface.co/datasets/jnhu323/MPRA_Dataset_Collection/blob/cd0c34c62113efbdd4f6081fbde525b3da4e1378/bioRxiv_2025_Castillo-Hair/HEK293.yaml
[hmc]: https://www.encodeproject.org/search/?type=Experiment&biosample_ontology.term_name=HMC3&status=released&format=json
[hmc2]: https://www.encodeproject.org/search/?type=Experiment&biosample_ontology.term_name=HMC-3&status=released&format=json
[hmcbio]: https://www.encodeproject.org/search/?type=Biosample&biosample_ontology.term_name=HMC3&format=json
[indices]: https://zenodo.org/api/records/17410822/files/data_splits_dhs_idx.h5/content
[loader]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/enhancerdesign/mpra.py
[manifest]: https://zenodo.org/api/records/17410822
[metadata]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/data/dhs_index/dhs64_training/selected_biosample_metadata.xlsx
[methods]: https://www.biorxiv.org/content/biorxiv/early/2025/09/30/2025.09.30.679565/DC1/embed/media-1.pdf?download=true
[models]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/models/README.md
[nb]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/data/mpra/make_data_splits.ipynb
[old]: https://zenodo.org/api/records/17148082
[paper]: https://www.biorxiv.org/content/10.1101/2025.09.30.679565v1.full
[pypibend]: https://pypi.org/project/bend2/1.0.2/#files
[readme]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/README.md
[refs]: https://www.encodeproject.org/search/?type=ReferenceEpigenome&status=released&biosample_ontology.classification=cell+line&organism.scientific_name=Homo+sapiens&award.project=ENCODE&limit=100&format=json
[releases]: https://api.github.com/repos/castillohair/enhancer-design/releases
[s1]: https://www.biorxiv.org/content/biorxiv/early/2025/09/30/2025.09.30.679565/DC2/embed/media-2.xlsx?download=true
[s7]: https://www.biorxiv.org/content/biorxiv/early/2025/09/30/2025.09.30.679565/DC8/embed/media-8.xlsx?download=true
[s8]: https://www.biorxiv.org/content/biorxiv/early/2025/09/30/2025.09.30.679565/DC9/embed/media-9.xlsx?download=true
[s9]: https://www.biorxiv.org/content/biorxiv/early/2025/09/30/2025.09.30.679565/DC10/embed/media-10.xlsx?download=true
[schema]: https://huggingface.co/datasets/jnhu323/MPRA_Dataset_Collection/blob/cd0c34c62113efbdd4f6081fbde525b3da4e1378/README.md
[splits]: https://zenodo.org/api/records/17410822/files/mpra_data_splits.json/content
[supp]: https://www.biorxiv.org/content/10.1101/2025.09.30.679565v1.supplementary-material
[targets]: https://raw.githubusercontent.com/calico/basenji/0.5/manuscripts/cross2020/targets_human.txt
[tree]: https://api.github.com/repos/castillohair/enhancer-design/git/trees/332f9682b7b10d3fd8a7973eb17848289ee1534f?recursive=1
[weights]: https://github.com/castillohair/enhancer-design/blob/332f9682b7b10d3fd8a7973eb17848289ee1534f/models/download_model_weights.py
[wheel]: https://files.pythonhosted.org/packages/d3/3f/c91f5d798f03eae9a34faf51b1c2ac76a95612a6966a99147b0eba559f24/bend2-1.0.2-py3-none-any.whl
[wheelmeta]: https://pypi.org/pypi/bend2/1.0.2/json
[zen]: https://zenodo.org/records/17410822
