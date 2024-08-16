For `PGSToolKit` to work, you'll need to create a specific python environment (3.7+) and install `PLINK2`, `bgenix`, `samtools`, `vcftools`, and `bcftools`. `PGSToolKit` should both work in the context of `Rocky8` (Linux) and macOS Sequoia with [`brew`](https://brew.sh). 

## Installation

### macOS

When you use macOS you can use [`brew`](https://brew.sh) to install missing packages. 


### Rocky8

You probably have no admin rights on a HPC, so nothing to report here.


### Step 1: install R

**On Rocky8**


```
cd /path_to_software
mkdir -v R-4.4.1 # (currently the latest version)
mkdir -v tmp
cd /tmp
wget http://cran-mirror.cs.uu.nl/src/base/R-3/R-4.4.1.tar.gz
tar -zxvf R-4.4.1.tar.gz
cd R-4.4.1
./configure --prefix=/path_to_software/R-4.4.1 --enable-java=no
make
make install
```

**On macOS Sequoia with `brew`**

Make sure to get the binary version of `r` instead of building it from sources - these prevents a lot of [issues](https://stackoverflow.com/questions/51289395/installing-packages-in-r-by-using-binary-instead-of-source-files-how-to-change) down the road.

```
brew install --cask r
```


**Installation R packages**

Next, install some R packages:

```
install.packages("e1071")
install.packages("ggplot2")
install.packages("data.table")
```

### Step 2: create pgstoolkit environment

We have `mambaforge3` installed on our cluster (and macOS Sequoia), so:

First, we create an environment.

```
mamba create --name pgstoolkit python=3.9
```

Next, we activate it.

```
mamba activate pgstoolkit 
```

Now, we're ready to install some packages.

```
mamba install conda-forge::bgenix
```

We also want `samtools`, `vcftools`, and `bcftools`. 

```
mamba install bioconda::samtools bioconda::bcftools bioconda::vcftools
```

Lastly, we make sure to get `tabix` and `bgzip` which are part of [`htslib`](http://www.htslib.org/download/).


```
mamba install bioconda::htslib
```

We need to install `PLINK2` for many of the data wrangling and the calculation of p-value threshold based polygenic scores. `PLINK2` can be downloaded [here](https://www.cog-genomics.org/plink/2.0/). Choose the right version for your system (Linux or macOS); it's probably best to work with the _alpha_ version.


```
mkdir -v path/to/plink
cd path/to/plink
wget https://s3.amazonaws.com/plink2-assets/alpha5/plink2_linux_x86_64_20240625.zip
unzip plink2_linux_x86_64_20240625.zip
cd ../
chmod -Rv a+rwx plink
```



