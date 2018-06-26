# Instructions on how to run the analysis jobs

## Running the analysis

Run the file:
```bash
cd $CMSSW_BASE/src/tthAnalysis/HiggsToTauTau
./tthAnalyzeRun_3l_1tau.py -m VHbb -v 2018Mar20 -e 2017
```
and wait until you're prompted to run the job exectution, e.g.
```bash
Start jobs ? [Y/n]
```
Press enter and wait til the script tells you `"Done"`. Or, you could decline and run `make` later:
```bash
make -f /home/$USER/ttHAnalysis/2017/2018Mar20/Makefile_3l_1tau -j 4
```
This runs a python script (`sbatch_analyze_3l_1tau.py`) which submits the analysis jobs to SLURM and waits them to complete.
The datacards are located under `datacards`; the run-lumi-event numbers of selected events are under `output_rle`.

## How to produce a synchronization Ntuple

TBD
