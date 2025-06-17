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

The **examples/** directory contains three files: **missing.vcf.gz**, **neutral.vcf.gz**, and **neutral.ms.gz**. **missing.vcf.gz**
contains genotypes with missing data. **neutral.vcf.gz** is a segment shorter than **missing.vcf.gz**. **neutral.ms.gz** contains 10 replicates of 200 haploid individuals in ms formatting.

### Missingness

The three methods for introducing missing data are mutually exclusive with each other.

#### Preserve Dispersal 

To introduce missing data using EGGS's method:

```
./eggs -m missing.vcf.gz < neutral.vcf.gz
```

#### Beta-Distribution 

To introduce missing data randomly:

```
./eggs -b missing.vcf.gz < neutral.vcf.gz
```
or equivalently
```
./eggs -b 0.720220,0.281234 < neutral.vcf.gz
```

#### Empirical Distribution

To introduce missing data with random dispersal from the distribution in a VCF file:

```
./eggs -r missing.vcf.gz < neutral.vcf.gz
```

### MS-Style Input

**EGGS** splits ms-replicates to separate VCF files.

```
./eggs -o neutral < neutral.ms.gz
```

Creates **neutral_rep1.vcf.gz**, **neutral_rep2.vcf.gz**, ..., **neutral_rep10.vcf.gz**.

### Visualize Missingness

Visualize the dispersal of missing data:

```
Rscript plotMissing.R bar missing.vcf.gz 
```

![image](https://github.com/user-attachments/assets/2b832d09-b922-4e1e-b8c2-ca15dcfc0837)

Visualize the distribution of missing data:

```
Rscript plotMissing.R his missing.vcf.gz
```

![image](https://github.com/user-attachments/assets/704e08c2-8d85-43af-b4ed-2db20a439e33)

## Citation