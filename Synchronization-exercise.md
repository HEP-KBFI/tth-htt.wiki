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

## Post-processing

You need to rename the output file to `tree_1.root`, copy the output file to `/hdfs` and edit `python/samples/tthAnalyzeSamples_2017_nanoAOD_sync.py` to include the full path to the output file.