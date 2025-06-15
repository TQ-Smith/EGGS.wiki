# EGGS v1.0

Written by T. Quinn Smith

Principal Investigator: Zachary A. Szpiech

The Pennsylvania State University

## Building

Precompiled executables are found in the **bin/** directory of the git repo.

### Building on MacOS and Linux

```
make
```

The compiled executable will be in the **bin/** directory.

## Options

```
EGGS v1.0
------------------

Written by T. Quinn Smith
Principal Investigator: Zachary A. Szpiech
The Pennsylvania State University

Usage: eggs [OPTIONS]

Reads from stdin and write to stdout unless -o is provided.
OPTIONS:
    -h,--help                       Print help.
    -u,--unphase                    Left and right genotypes are swapped with a probability of 0.5
    -p,--unpolarize                 Biallelic site alleles swapped with a probability of 0.5
    -s,--pseudohap                  Pseudohaploidize all samples. Automatically removes phase.
    -o,--out        STR             Basename to use for output files instead of stdout.
    -m,--mask       VCF             Filename of VCF to use as mask for missing genotypes.
    -b,--beta       VCF/STR         Calculate mu/sigma of missingness per site from VCF or supply as
                                        values as "mu,sigma". Defines beta dsitribution for missingness.
    -r,--random     VCF             Calculates proportion of missing samples per site from VCF and uses that
                                        distribution to randomly introduce missing genotypes.
    -l,--length     INT             Only used with ms-style input. Sets length of segments in base-pairs.
                                        Default 1,000,000 base-pairs.
```

## Functionality

**EGGS** reads standard text or GZIP from stdin and writes to stdout in GZIP format. 

### Example Data

The **examples/** directory contains three files: , **neutral.vcf.gz**, and **neutral.ms.gz**. **neutral.vcf.gz** is the first replicate from **neutral.ms.gz**, which contains 10 replicates of 200 haploid individuals simulated under neutral conditions.

### Unphase Genotypes

```
./eggs -u < neutral.vcf.gz > unphased.vcf.gz
```

### Unpolarize Genotypes

```
./eggs -p < neutral.vcf.gz > unpolarized.vcf.gz
```

### Pseudohaploidize Genotypes

```
./eggs -s < neutral.vcf.gz > pseudohap.vcf.gz
```

### Missingness

The three methods for introducing missing data are mutually exclusive with each other.

#### Preserve Dispersal 

#### Beta-Distribution 

#### Empirical Distribution

### MS-Style Input

**EGGS** splits ms-replicates to seperate VCF files.

```
./eggs -o neutral < neutral.ms.gz
```

Creates **neutral_rep1.vcf.gz**, **neutral_rep2.vcf.gz**, ..., **neutral_rep10.vcf.gz**.

### Visualize Missingness

## Citation

## References
