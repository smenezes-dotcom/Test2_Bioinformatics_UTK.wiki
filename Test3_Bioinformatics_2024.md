Question 1

I used the following command to create my directory and starts the test 3:

```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
mkdir smenezes
cd smenezes
```

Then I created the directory for genome assembly:

```
mkdir 1_flye
cd 1_flye
```

I used the following command to symbolic link to assemble the reads from the genome:

```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
```

Then, I used this command to install the Flye program which will be used to do the Assembly:

```
conda create -n flye bioconda::flye
conda activate flye
```

