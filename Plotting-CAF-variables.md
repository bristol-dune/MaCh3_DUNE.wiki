# CAF variable plotting

Below are some instructions on how to run an example `jupyter` notebook to plot some `CAF` variables.

## Preliminaries

1. Navigate to your `DUNE_Mach3` folder, and execute `git pull` to get the latest copy of the `stoyan/anoa_project_26_27` branch.

## Setting up the `conda` environment

You will run the `jupyter` notebook, in a dedicated `conda` environment with the requisite packages.

1. Install `conda`
```
wget -nv https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
CONDA_INSTALL_PATH=/software/$USER/miniconda
bash miniconda.sh -b -p ${CONDA_INSTALL_PATH}
PATH=${CONDA_INSTALL_PATH}/bin:$PATH; export PATH
rm -f miniconda.sh
conda config --add channels conda-forge
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda update -y --all
conda init
conda config --set auto_activate false
```

2. Create the `conda` environment.
```
conda create -y -n dune-atmo-plot matplotlib root=6.28.12 pandas ipykernel
conda activate dune-atmo-plot
```

N.B. For subsequent logins you will only need to run this command
```
conda activate dune-atmo-plot
```

## Running example notebook

1. Open the `DUNE_Mach3` folder you already have using `VS Code`, and then open the notebook `Scripts/example_caf_plots.ipynb`

2. Select the kernel for the notebook, under `Python Environments...`, you should see listed the `conda` environment created previously

3. Click `Run All`, you should see a plot appear shortly