Below you will find instructions on how run an example log likelihood (LLH) scan.

## Scan and sample configuration

The parameters controlling the `LLH` scan (e.g. parameters to scan, number of steps), and the sample used in the scan are stored under `Configs`. An example scan configuration has been prepared: `Configs/LLHScan_Atmospherics.yaml`. This top-level configuration file includes a number of other configuration files containing parameters related to the sample being used, as well as parameters which we will discuss at a later stage.

The most relevant configuration files and sections for our initial scan are enumerated below.

### `DUNESamples:` 
The file, `Configs/Samples/SampleHandler_FD_Atm.yaml`, contains the parameters relevant to the sample of our simulated atmospheric neutrino interactions. The key variables are:

* `InputFiles`: the path to the `.root` file containing our simulated data
* `AnalysisOptions`: parameters relevant to the overall sample. For example, `FCPCSeparation`, controls which events are categorised as fully contained (`FC`), or partially contained (`PC`). 
* `Samples`: the names of the sub-samples or selections we will split our data into. For example, (`nu_e` or `nu_mu` like interactions).
* For each sub-sample name, e.g. `Atm_FC_nuelike`: the sample variables and their binning for the relevant sub-sample.
  * `SampleTitle`: the sample title
  * `Binning`: the variable and bid edges for the histograms used in the likelihood calculation
    * `VarStr`: list of variables for histograms
    * `VarBins`: bin edges for the histogram variables
  * `SampleOptions/IsELike`: flag indicating whether the sample is electron (`True`) or muon (`False`) like

### `OscillationParameters:`
This section defines the oscillation parameters which will be used to compute our Asimov data sample.

### `OutputFile:`
The name of the `.root` file containing the output from the `LLH` scan.

### `LLHScan`
* `LLHScanSkipVector`: a list of parameters for which we will `not` perform the scan.
* `LLHScanPoints`: the number of points for our scan
* `ScanRanges`: a map of parameters names, and associated scan range

## Perform an LLH scan
To perform an LLH scan, you will use the `LikelihoodScan` app with the configuration file discussed above.

### Run the app with configuration file above.
```
./build/bin/LikelihoodScan Configs/LLHScan_Atmospherics.yaml
```

### Check the app console output for expected behaviour, including any error messages

1. You should see the `MaCh3` welcome message, followed by information describing configuration parameters provided to the application. If there are no issues, you should start seeing messages notifying you about the progress of processing the data: 

```
[SampleHandlerAtm.cpp][info] 	Processing entry: 0/2884703
[SampleHandlerAtm.cpp][info] 	Processing entry: 288470/2884703
```

`N.B.` Warnings such as
```
[SampleHandlerAtm.cpp][warning] Skipping entry 13422/2884703 -> Reconstructed Cosine Z is NAN
``` 
are expected. They are raised for events which were not reconstructed correctly.
    
2. After some time, which depends on the size of your sample, among other things, you should see a message with the total number of events successfully processed: 

```
[SampleHandlerBase.cpp][info] Total number of events is: 2853558
```

3. Then you should see a message informing you that the scan is starting:
```
[FitterBase.cpp][info] Starting RunLLHScan
```

4. This will be followed by a progress bar for each parameter being scanned:
```
[FitterBase.cpp][info] Scanning  sin2th_12 with 50 steps, from [0.29 , 0.32], CV = 0.30
[Monitor.cpp][info] [>                   ]   0/50 (0%)
[Monitor.cpp][info] [====>               ]  10/50 (20%)
[Monitor.cpp][info] [========>           ]  20/50 (40%)
[Monitor.cpp][info] [============>       ]  30/50 (60%)
[Monitor.cpp][info] [================>   ]  40/50 (80%)
```

5. When the scan has finished, you will see information about the total time taken:
```
[FitterBase.cpp][info] 0 steps took 4.91e+02 seconds to complete. (infs / step).
[FitterBase.cpp][info] 0 steps were accepted.
```

The results of the scan should be stored in the `OutputFile` name specified in the configuration file.