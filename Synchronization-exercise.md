# Introduction

In the synchronization exercise we want to compare our analysis FW to other groups' FWs at the Ntuple level.
We consider two types of synchronizations:
- synchronization at the object level: to check how compatible the reconstructed objects are
    - do we apply the same energy corrections (to jets, leptons);
    - are we using the correct tau ID discriminant;
    - how are the objects cleaned;
    - are the object-level variables computed the same way in all implementations;
    - etc etc;
- synchronization at the event level: to check if the event-level cuts are implemented correctly.

The trees and branches in the output Ntuple should be named according to some kind of nomenclature that all groups have agreed to follow.
In 2017 analysis we decided on the nomenclature as explained [here](https://gitlab.cern.ch/ttH_leptons/doc/blob/master/2017/synchronization_taus.md#1022-b-event-selection) and [here](https://gitlab.cern.ch/ttH_leptons/doc/blob/master/2017/taus/sync/vars.md).

For the object level synchronization we have a dedicated analysis executable `analyze_inclusive` which doesn't select any events but computes proper objects used in the analyses.
The standard analyses -- `0l+2tau`, `1l+2tau` etc all the way to `4l`, including the three CRs (`ttW`, `ttZ`, `WZ`) are capable of producing event-level sync Ntuples.
The sync Ntuples are produced not only for the signal regions (SRs) but also for fake application regions (ARs), flip ARs and MC closure regions (when applicable).
We also have the capability to produce the sync Ntuples with the following shape uncertainties: `central`, `JES`, `JER`, `tauES`, `UnclusteredEn`, `btag`.

The following examples are based on 2017 era.

# Sync Ntuple production

## Ntupelization

The starting point for all groups is a ttH signal MC MINIAODSIM file, which is Ntupelized by each group individually.
In our framework we use our [custom nanoAO fork](https://github.com/HEP-KBFI/cmssw) to Ntupelize the MINIAOD file:
```bash
cmsRun $CMSSW_BASE/src/tthAnalysis/NanoAOD/test/nano_cfg_sync_2017.py &> log.txt
```
Even though we have already Ntupelized the whole sample, there is no such Ntuple available that is derived only from this MINIAOD file.
When we Ntupelize complete datasets with CRAB, we lose the one-to-one correspondence between the MINIAOD and nanoAOD files because each CRAB job either processes multiple MINIAOD files or splits them between multiple jobs to match the target event count in the output file (50k or less).

## Post-processing

You need to rename the output file to `tree_1.root`, copy the output file to `/hdfs` and edit `python/samples/tthAnalyzeSamples_2017_nanoAOD_sync.py` to include the full path to the output file.
Then you can proceed with post-processing the Ntuple by executing
```bash
./test/tthProdNtuple.py -e 2017 -v 2018Nov07 -m sync -O
```
**NB!** The Ntuples used in regular analysis are not produced with the `-O` flag.
The flag does not smear the jets and thus not recompute MET with the smeared jets, i.e. we use "nominal" jets.
We use this option only in the synchronization because other groups do not smear the jets; if we were to enable this feature during the synchronization exercise it would difficult to disentangle this effect from other (potentially more serious) problems that may arise in the synchronization.
The output file should be written to `python/samples/tthAnalyzeSamples_2017_sync_nom.py`.

However, in some cases it would be nice to see how large impact smearing the jets would have.
In that case it makes sense to post-process the sync Ntuple again without the -O flag, put the output Ntuple into a different sample dictionary (`python/samples/tthAnalyzeSamples_2017_sync.py`) and perform synchronization exercise with ourselves.

## Producing the sync Ntuple

To get the final sync Ntuple that can be compared to that provided by other groups, you need to run the following command:
```bash
./test/tthSyncNtuple.py -e 2017 -v 2018Nov07 -O -o sync_Tallinn_v30.root
```
**NB!!** Notice again the `-O` flag!
It has the same meaning as before: the jets in the input Ntuple are not smeared and MET not recomputed.

This script (`tthSyncNtuple.py`) is actually a wrapper for running multiple analyses all at once where each analysis job is told to produce a sync Ntuple from a single signal Ntuple.
The workflow then `hadd`s the files together into a file specified by `-o` option.

The output file can be found in
`/hdfs/local/$USER/ttHAnalysis/2017/2018Nov07/sync_ntuple/sync_Tallinn_v30.root`.

This file contains many trees, including `syncTree`, which is used for object-level synchronization; other event-level trees are named after the convention `syncTree_$CHANNEL_$REGION`.
The tree structure is the same regardless of the tree.
As mention earlier, the workflow also supports the production of sync Ntuple for various cases of systematic uncertainties.
Although we are currently (as of writing) the only group who has implemented this feature and at first glance would seem like it's unnecessary use-case, it's actually a useful way of quantifying the effects of various shape uncertainties at the sync Ntuple level.
Synchronizing with ourselves on central vs shape uncertainties serves as a preliminary sanity check because running whole analyses with various shape uncertainties is very expensive in terms of computing and human time, and we would want to catch the mistakes as early as possible.

# Comparing the sync Ntuples

There are three-four major tools available in our FW that makes it relatively easy to find out discrepancies in the sync Ntuples:
- `compare_sync_objects.py` which compares object level sync Ntuples by counting the number of dR-matched objects;
- `compareRootRLENumbers.py` which compares event level sync Ntuples by performing various set operations based on the run, lumi and event numbers in each channel and region;
- `compareSyncNtuples.C` which is a macro for producing plots of variables taken from object level sync Ntuple;
- `tthSyncNtuple.py` to rerun the sync Ntuple production on the events that other groups select but we reject.

## Comparing at the object level

...

## Comparing at the event level

The synchronization at the event level is based on the run, lumi and event (RLE) numbers in each channel and analysis region.
If a group provides only the RLE numbers and nothing else, you can still use this information to build a minimal sync Ntuple for the event selection; example:

```python
#!/usr/bin/env python

import ROOT
import array

input_map = {
  'syncTree_2lSS_SR'    : '2lss_sr.txt',
  'syncTree_3l_SR'      : '3l_sr.txt',
  'syncTree_ttWctrl_SR' : 'ttW_CR.txt',
  'syncTree_ttZctrl_SR' : 'ttZ_CR.txt',
  'syncTree_WZctrl_SR'  : 'wz_CR.txt',
}

fn = 'sync_tree.root'
f = ROOT.TFile.Open(fn, 'recreate')
for tree in input_map:
  tree_obj = ROOT.TTree(tree, tree)
  
  run = array.array('I', [0])
  lumi = array.array('I', [0])
  evt = array.array('L', [0])
  
  tree_obj.Branch("run", run, "run/i")
  tree_obj.Branch("ls", lumi, "ls/i")
  tree_obj.Branch("nEvent", evt, "nEvent/l")
  
  input_rles = input_map[tree]
  with open(input_rles, 'r') as input_f:
    for line in input_f:
      rles = list(map(int, line.rstrip('\n').split(':')))
      if len(rles) != 3:
        continue
      run[0] = rles[0]
      lumi[0] = rles[1]
      evt[0] = rles[2]
      
      tree_obj.Fill()
  tree_obj.Write()

f.Close()
```

### Generate sync tables

With the following command:

```bash
compareRootRLENumbers.py \
  -i group_1.root group_3.root group_2.root \
  -n GroupName1 GroupName3 GroupName2 \
  -T -v -f \
  -o ~/path/to/results \
  -t syncTree_2lSS_SR syncTree_3l_SR syncTree_WZctrl_SR syncTree_ttWctrl_SR syncTree_ttZctrl_SR
```
you'll generate various tables which are helpful for determining any discrepancies between two groups.
The meaning of the flags and options are the following:
- `-i` takes a list of full paths to the (event-level) sync Ntuples;
- `-n` takes a **complementary** list of group names separated by a space (the order in which you pass these labels must match to the order in which you specify the input ROOT files)
- `-T` generates various cross-tables
- `-v` increases the on-screen verbosity level
- `-o` tells where to store the tables
- `-f` creates the output directory specified by `-o` if it doesn't exist
- `-t` lists the tree names on which you want to synchronize on; if this option is not used, all trees are taken into account

For more options, see `compareRootRLENumbers.py -h`.
