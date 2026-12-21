# GMS560_config
A repository for storing Uppsala specific configurations of the GMS560 pipeline for running in production

## Testing a new version on Marvin

The test is run on the Jenkins/validation samples with the Marvin production profile. Two changes are made to the production settings:

- Jobs run on the `low,low_bkup` partitions instead of `hi`.
- The resources make the run deterministic, so results can be compared between test runs (same settings as the Jenkins tests in Twist_Solid, `.tests/jenkins/resources.yaml`):
  - `fastp_pe` and `fastp_pe_arriba` run on 1 thread, since fastp writes reads in a different order with several threads.
  - `samtools_sort` gets 100 MB, so samtools sort spills to disk and sorts reads at the same position in the same order every time.

All other resources, for example for JuLI and FuSeq_WES, are the production values, so run times can be compared with production runs.

`VERSION` names the test folder. `REF` is what is checked out: `develop` to test before the release, or the release tag once it exists.

```bash
VERSION=v1.12.0          # the version being tested, names the folder
REF=develop              # what to check out: develop before the release, or $VERSION once it is tagged
cd /projects/wp1/nobackup/ngs/klinik/test_data/twist_solid/
mkdir $VERSION
cd $VERSION
module add slurm-drmaa
git clone https://github.com/genomic-medicine-sweden/Twist_Solid.git
cd Twist_Solid
git checkout $REF
git log -1 --format="$REF %h %ci" > tested_commit.txt
git clone https://github.com/clinical-genomics-uppsala/GMS560_config.git
cp /projects/wp1/nobackup/ngs/klinik/test_data/twist_solid/v1.4.3/Twist_Solid/main/*.tsv .

# Test jobs on the low partitions instead of hi
sed -i 's/--partition=hi/--partition=low,low_bkup/' GMS560_config/profiles/Marvin/production/config.yaml
grep -o -- "--partition=[^ ]*" GMS560_config/profiles/Marvin/production/config.yaml

# Deterministic resources: production resources + 1-thread fastp + disk-spilling samtools sort
cp GMS560_config/config/Marvin/resources_production_marvin.yaml resources_deterministic.yaml
sed -i -E '/^fastp_pe(_arriba)?:/,/^$/{s/^(  threads:).*/\1 1/; s/^(  mem_mb:).*/\1 6144/}' resources_deterministic.yaml
printf '\nsamtools_sort:\n  mem_mb: 100\n' >> resources_deterministic.yaml
grep -A4 -E "^(fastp_pe|fastp_pe_arriba|samtools_sort):" resources_deterministic.yaml

source ~/Snakemake/venv/bin/activate
pip install -r requirements.txt
screen -S ${VERSION}_test
snakemake --profile GMS560_config/profiles/Marvin/production/ -s workflow/Snakefile --notemp \
  --config resources=resources_deterministic.yaml
```

`tested_commit.txt` records which commit was tested, which matters when `REF` is a branch.

If `REF` changes after a test (for example new commits on develop), update the folder with `git pull` and the `git log -1 ...` line, and rerun snakemake.

Changing resources does not make Snakemake rerun jobs. In a folder that has already been run with other resources (for example the production ones), force the affected rules and everything downstream to rerun:

```bash
snakemake --profile GMS560_config/profiles/Marvin/production/ -s workflow/Snakefile --notemp \
  --config resources=resources_deterministic.yaml \
  --forcerun prealignment_fastp_pe prealignment_fastp_pe_arriba alignment_samtools_sort
```
