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
---------

Written by T. Quinn Smith
Principal Investigator: Zachary A. Szpiech
The Pennsylvania State University

Usage: eggs [OPTIONS]

Reads from stdin and writes to stdout by default.
OPTIONS:
    -h,--help                       Print help and exit.
    -e,--eigenstrat GENO,SNP,IND    Ignores all other options except -o. Reads in EIGENSTRAT/ANCESTRYMAP files
                                         and outputs VCF equivalent. Assumes all sites have REF and ALT alleles.
                                         No hash checking is performed as in ADMIXTOOLS.
    -u,--unphase                    Left and right genotypes are swapped with a probability of 0.5
    -p,--unpolarize                 Biallelic site alleles swapped with a probability of 0.5
    -s,--pseudohap                  Pseudohaploidize all samples. Automatically removes phase.
    -g,--seqerr     DOUBLE          Simulate next-generation sequencing error. For biallelic sites, switch allele
                                         to other allele with probability DOUBLE. Ignored when -d or -s is used.
    -o,--out        STR             Basename to use for output files instead of stdout.
    -m,--mask       VCF             Filename to use as mask for missing genotypes.
                                         Number of records must be greater than input.
    -b,--beta       VCF/STR         Calculate mu/sigma of missingness per site from VCF or supply as
                                        values as "mu,sigma". Defines beta distribution for missingness.
    -r,--random     VCF             Calculates proportion of missing samples per site from file and uses that
                                        distribution to randomly introduce missing genotypes.
    -d,--deamin     STR             Two comma-seperated proportions "prob1,prob2" where prob1 is the probability
                                        the site is a transition and prob2 is the probability of deamination.
    -l,--length     INT             Only used with ms-style input. Sets length of segment in base-pairs.
                                        Default 1,000,000 base-pairs if not provided or invalid.
    -a,--hap                        Split diploid to seperate samples.
                                        For ms-style input, lineages are their own sample in VCF output.
    -x,--ms                         Output ms-style replicates. Cannot use missing data options.
                                        If a genotype is missing, then the ancestral is used. If multiallelic VCF site,
                                        then any alternative alleles are treated as derived.
    -t,--stats                      Print summary statistics for missingness at the individual and locus level.
                                        With -o, produce .ind.tsv and .loci.tsv files.
                                        Ignore other options. Only used with VCF input.
    -k,--keep                       Keep INFO tags in header and in VCF records.
```

## Functionality

**EGGS** reads standard text or GZIP from stdin and writes to stdout in GZIP format. 

### Example Data

The **examples/** directory contains three files: **empirical.vcf.gz**, **sim.vcf.gz**, and **sim.ms.gz**. **empirical.vcf.gz**
contains missing genotypes. **sim.vcf.gz** is a segment without missing genotypes. **sim.ms.gz** contains 10 replicates of 200 haploid individuals in ms formatting.

### Examples

We now display the functionality of EGGS with examples.

#### Convert EIGENSTRAT/ANCESTRYMAP to VCF
```
eggs -e 1240k_public.geno,1240k_public.snp,1240k_public.ind | zcat | bgzip -c > 1240k.vcf.bgz
```

**NOTE:** For larger EIGENSTRAT files, such as 1240k, this command will take ~45min to complete since EGGS is single threaded. We purposely compress this with bgzip for indexing, and later, extracting samples.

#### Unphase Genotypes
```
eggs -u < sim.vcf.gz
```

#### Unpolarize Genotypes
```
eggs -p < sim.vcf.gz
```

#### Pseudohaploidize
```
eggs -s < sim.vcf.gz
```

#### Deamination
```
eggs -d 0.7,0.05 < sim.vcf.gz
```

#### Missingness Statistics
```
eggs -v < empirical.vcf.gz
```

#### Split Lineages
```
eggs -a < sim.vcf.gz
```
or
```
eggs -a < sim.ms.gz
```

#### Convert to MS-style output
```
eggs -x < sim.vcf.gz
```

#### Random Missing Genotypes
```
eggs -r empirical.vcf.gz < sim.vcf.gz
```

#### Beta Distribution Missing Genotypes
```
eggs -b empirical.vcf.gz < sim.vcf.gz
```
or
```
eggs -b 0.1,0.2 < sim.vcf.gz
```

#### Dispersal and Distribution (EGGS's Method)
```
eggs -m empirical.vcf.gz < sim.vcf.gz
```

#### Make Replicates Look Like aDNA
```
eggs -b 0.1,0.2 -u -p -d 0.7,0.05 -s < sim.ms.gz
```

## Citation