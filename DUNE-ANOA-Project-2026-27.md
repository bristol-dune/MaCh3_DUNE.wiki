Welcome to the DUNE Atmospheric Neutrino Oscillation Analysis (`ANOA`) Project page. Below you will find instructions on how run an example log likelihood (LLH) scan.

## Preliminaries

1. Follow [Using DUNE_Mach3 on hm01.dice.priv](https://github.com/bristol-dune/MaCh3_DUNE/wiki/Using-DUNE_Mach3-on-hm01.dice.priv) to get set up for running `DUNE_MaCh3` on `hm01.dice.priv`. Use the branch `stoyan/anoa_project_26_27`.

2. Create `symbolic links` pointing to data files needed for this project. This will need to be done for each instance of a `Mach3_DUNE` repository.
```
cd ~/dune_anoa_project/MaCh3_DUNE # replace path with actual path to MaCh3_DUNE
ln -s /storage/1/st15719/dune/atmo/Mach3_Inputs/CAFs/ Inputs/Atmospherics/
ln -s /storage/1/st15719/dune/atmo/Mach3_Inputs/ProdHeightDist_E561_cZ520_N1_hbin2.5.root Inputs/Atmospherics/
```
 
## LLH scan

Follow [Performing an LLH scan](https://github.com/bristol-dune/MaCh3_DUNE/wiki/Performing-an-LLH-scan) to run an example `LLH` scan.