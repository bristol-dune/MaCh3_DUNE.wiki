## Installing `DUNE_Mach3` on `hm01.dice.priv`

1. Log into `hm01.dice.priv` using `ssh` and your UoB account
2. Create a folder for your project, and navigate into it, e.g.:
```
mkdir -p ~/dune_anoa_project
cd ~/dune_anoa_project #replace path with actual directory used
```
3. Get a copy of this repository using ssh for authentication
```
git clone git@github.com:bristol-dune/MaCh3_DUNE.git # append "-b <desired branch name>" if a particular branch is desired
```

`N.B.` You will need a github account, with an ssh key on hm01, associated with it. See [generate ssh key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key) and [add ssh key to github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=windows&tool=webui).

`N.B.` Your github account will need to be added to the bristol-dune GitHub organisation

4. Source the following script to load software libraries needed by `Mach3_DUNE`.
```
cd MaCh3_DUNE
source setup_dune_env.sh
```
5. Build the software
```
mkdir build
cd build
cmake -DMaCh3_GPU_ENABLED=OFF ..
make -j 8
make install
```

## Setting up runtime environment for `DUNE_Mach3` on `hm01.dice.priv`

Follow these steps every time you need to use `DUNE_Mach3` in a fresh shell.

1. Source the following script to load software libraries needed by `Mach3_DUNE`.
```
cd MaCh3_DUNE
source setup_dune_env.sh
```
2. Source the following script to set the library paths for `Mach3_DUNE` compiled objects.
```
source setup_dune_mach3_env.sh
```

`N.B.` If `setup_dune_mach3_env.sh` does not exist create it by executing the command below.

```
echo "export OMP_NUM_THREADS=8" > setup_dune_mach3_env.sh
echo "source ./build/bin/setup.MaCh3.sh" >> setup_dune_mach3_env.sh
echo "source ./build/bin/setup.MaCh3DUNE.sh" >> setup_dune_mach3_env.sh
echo "source ./build/bin/setup.NuOscillator.sh" >> setup_dune_mach3_env.sh
chmod +x setup_dune_mach3_env.sh
```