## Conda Tutorial and Setup

### Motivation

One of the most tedious, time-consuming, and sometimes problematic challenges in bioinformatics is installing software. Package management systems such as 
[conda](https://en.wikipedia.org/wiki/Conda_(package_manager)) simplify this process by
managing software sources and dependencies. 

![Dependency comic from XKCD](https://imgs.xkcd.com/comics/dependency.png)


### Conda environments

A virtual environment consists of a set of isolated software packages.

Virtual environments allow us to reliably run and re-run tasks in a controlled, reproducible setting. In addition to creating tailored environments, one can also export, save, and share environments, allowing others to replicate experiments in the same setting that they were originally conducted in. Conda environments are especially useful for tools with complex dependencies.

With conda, we can create multiple virtual environments for different tasks.

![Conda environments](https://geohackweek.github.io/datasharing/assets/img/conda/conda-env2.jpeg)

### Anaconda or miniconda?

When setting up conda, one can choose to install Anaconda or Miniconda. Anaconda comes with default installation of over 1500 commonly used data science projects; this can take [over 3GB of space](https://conda.io/projects/conda/en/latest/user-guide/install/download.html#cryptographic-hash-verification), and is not usually recommended for using on your personal laptop. Miniconda comes with only the basics, and requires additional setup. Miniconda can do everything that Anaconda can do, and the primary consideration when choosing between the two is space. 

For many bioinformatics projects, we typically use Miniconda or Anaconda to create very specific environments tailored to the experimental setup. 

![Anaconda vs Miniconda](https://miro.medium.com/max/1200/1*O5Jgl-KFuvUyujAZhXHYlQ.png)

### Bioconda

Conda packages are separated into different repositories. For example, many of the commonly used packages can be installed from the `default` channel. `bioconda` is a [conda channel](https://bioconda.github.io) that is specific to bioinformatics software.  

## Initial setup

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.9.2-Linux-x86_64.sh
echo 'b4e46fcc8029e2cfa731b788f25b1d36  Miniconda3-py39_4.9.2-Linux-x86_64.sh' | md5sum -c -
bash Miniconda3-py39_4.9.2-Linux-x86_64.sh
```

#### Add channels

```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
#### Check version and list out available environments

```bash
conda –version
conda env list 
# The environment with the star (*) is the environment that is currently active
```

#### Create a conda environment for Telescope + download telescope

The Git repository for Telescope can be found [here](https://github.com/mlbendall/telescope).

```bash
conda create -n telescope_env
```

What does the code mean?
* `conda create`: command for creating the enviroment
* `-n telescope_env`: assign the name "telescope" to the environment

#### Activate conda environment and install Telescope

```bash
conda activate telescope_env
conda install -c bioconda telescope
```

#### Look at the Telescope manual and run the test

```bash
telescope -h # look at the help menu and commands
telescope assign -h # look at specific help menu for telescope assign
eval $(telescope test) # run test

```

### Helpful Resources
* [Instructions for installing Miniconda](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)
* [Conda cheat sheet](https://conda.io/projects/conda/en/latest/user-guide/install/download.html#cryptographic-hash-verification)
