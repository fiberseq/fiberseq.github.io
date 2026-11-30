# Data Access

## Broadly Consented Data Downloads

We provide access to broadly consented Fiber-seq data that can be used by researchers for various genomic studies.

### Available Datasets

Our broadly consented datasets include the following samples:

- **CHM1**: Complete hydatidiform mole cell line
- **CHM13**: Complete hydatidiform mole cell line (GRCh38 alignment)
- **CHM13_DSA**: CHM13 data aligned against the DSA (T2Tv2.0)
- **GM12878**: Lymphoblastoid cell line from Coriell Cell Repository
- **HG002**: Human genome reference sample (Ashkenazi Jewish trio son)
- **K562**: Chronic myelogenous leukemia cell line

All samples are processed with FIRE (Fiber-seq Inferred Regulatory Elements).

### Data Formats

All datasets are provided in standard formats:

- **Fiber-seq CRAM files**: Primary data format containing m6A calls and nucleosome positions
- **Processed FIRE outputs**: Summary statistics, peaks, and aggregated results

### Download Instructions

#### Browse Available Data

You can explore all available samples using the AWS CLI:

```bash
aws s3 ls --no-sign-request --endpoint-url https://s3.kopah.uw.edu s3://stergachis/public/FIRE/broadly-consented/
```

#### Download Data

To download specific samples or datasets, use the AWS CLI with the following pattern:

```bash
aws s3 sync --no-sign-request --endpoint-url https://s3.kopah.uw.edu s3://stergachis/public/FIRE/broadly-consented/[SAMPLE_NAME]/ ./[LOCAL_DIRECTORY]/
```

For example, to download CHM13 data:

```bash
aws s3 sync --no-sign-request --endpoint-url https://s3.kopah.uw.edu s3://stergachis/public/FIRE/broadly-consented/CHM13/ ./CHM13_data/
```

### Data Use Guidelines

When using our broadly consented data, please:

- Cite the original studies and data contributors

## HPRC Release 2 (HPRCv2) Fiber-seq Data

We provide Fiber-seq data for the HPRC Release 2 samples: aligned CRAMs, the Fiber-seq pangenome graph, and FIRE peak calls. All files are in the public `s3://stergachis/public/HPRCv2/` bucket on Kopah and download without credentials.

### HPRCv2 Fiber-seq CRAMs

These CRAMs contain m6A calls, MSP calls, and nucleosome calls for each of the HPRCv2 samples with Fiber-seq data. They are CRAM 3.1 files and need samtools/htslib 1.22 or newer to read.

#### HPRC AWS bucket (DSA alignments)

The official HPRC copies are aligned to each sample's donor-specific assembly (DSA), with the DSA embedded in the CRAM, so no external FASTA is needed. They live under `raw_data/{nanopore,PacBio_HiFi}/fiberseq/` in each sample's directory of `s3://human-pangenomics/working/` (HG002 is under `HPRC_PLUS/`). The HPRC index tables list every file with its S3 path and sequencing metadata:

- [data_fiberseq_hifi_release2_v1.0.index.csv](https://github.com/human-pangenomics/hprc_intermediate_assembly/blob/main/data_tables/sequencing_data/data_fiberseq_hifi_release2_v1.0.index.csv) (PacBio HiFi)
- [data_fiberseq_ont_release2_v1.0.index.csv](https://github.com/human-pangenomics/hprc_intermediate_assembly/blob/main/data_tables/sequencing_data/data_fiberseq_ont_release2_v1.0.index.csv) (ONT)

For example:

```bash
aws s3 cp --no-sign-request s3://human-pangenomics/working/HPRC_PLUS/HG002/raw_data/PacBio_HiFi/fiberseq/HG002.dsa.cram .
```

#### Stergachis lab bucket (DSA and GRCh38 alignments)

Our Kopah bucket has the same data aligned both to the DSA (`dsa`) and to GRCh38 (`shared.ref`):

```bash
aws s3 ls --no-sign-request --endpoint-url https://s3.kopah.uw.edu 's3://stergachis/public/HPRCv2/FIRE-bams/'
```

### HPRCv2 Fiber-seq Pangenome Graph

The FIRE peaks below are called on a pangenome graph built from the HPRCv2 Fiber-seq samples. The graph is a single GBZ file (4.5 GB) that you can read with [vg](https://github.com/vgteam/vg) or other GBZ-aware tools.

Download it directly:

```bash
curl -O https://s3.kopah.uw.edu/stergachis/public/HPRCv2/graphs/FiberHPRC_allchrSplit.full_w_missing_chrs.gbz
```

Or with the AWS CLI:

```bash
aws s3 cp --no-sign-request --endpoint-url https://s3.kopah.uw.edu s3://stergachis/public/HPRCv2/graphs/FiberHPRC_allchrSplit.full_w_missing_chrs.gbz .
```

### HPRCv2 FIRE Peaks

We provide union peak calls, made on the pangenome graph above, for the HPRCv2 Fiber-seq samples. These peaks are called on donor-specific assemblies and then projected to multiple coordinate systems. For full column definitions, thresholds, and methodology, see the
  [README](https://s3.kopah.uw.edu/stergachis/public/HPRCv2/FIRE-peaks/union-peaks-README.md) included in the bucket.

#### Available files

**Union peaks** (every sample × consensus peak that passes in at least one sample):

  | File | Coordinates |
  |------|-------------|
  | `union-peaks-cons.bed.gz` | Pangenome graph consensus (shown in T2T-CHM13 coords when possible) |
  | `union-peaks-chm13.bed.gz` | T2T-CHM13 reference paths |
  | `union-peaks-asm.bed.gz` | Per-sample assembly contigs |
  | `union-peaks-hg38.bed.gz` | GRCh38 liftover |

**Called peaks** (filtered to sites passing thresholds: FIRE coverage ≥ 4, fraction accessible ≥ 0.2):

  | File | Coordinates |
  |------|-------------|
  | `peaks-cons.bed.gz` | Pangenome graph consensus (shown in T2T-CHM13 coords when possible) |
  | `peaks-chm13.bed.gz` | T2T-CHM13 reference paths |
  | `peaks-asm.bed.gz` | Per-sample assembly contigs |
  | `peaks-hg38.bed.gz` | GRCh38 liftover |

All files are bgzipped BED files with a `#chrom` header line and tabix indices (`.tbi`).

#### Download

Browse available files:
```bash
aws s3 ls --no-sign-request --endpoint-url https://s3.kopah.uw.edu 's3://stergachis/public/HPRCv2/FIRE-peaks/'
```

Download all peak files:
```bash
aws s3 sync --no-sign-request --endpoint-url https://s3.kopah.uw.edu s3://stergachis/public/HPRCv2/FIRE-peaks/ ./FIRE-peaks/
```
