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

There are two main tools to tackle the object level synchronization: `compareSyncNtuples.C` and `compare_sync_objects.py`.
The former is used to produce a bunch of plots that compare all branches in each tree between any two groups.
It's a very useful tool that shows how well each and every object- and event-level variable agree in all channels and regions.
However, the downside is that one needs to sift through a huge number of plots by hand.
For instance, if there are 5 groups that each have provided 20 sync trees containing 50 variables, there will be `C(5; 2) * 20 * 50 = 30'000` plots.
Although, to be fair we're only interested in how well are *we* in sync with the other groups (`C(5; 2) -> C(5; 1) = 5`) and in the object level-sync we should only look at the inclusive tree (called `syncTree`: `20 -> 1`), which leaves only `5 * 50 = 250` plots.

When looking at the sync plots, you should pay attention to the following:
- are the variables cut off differently between the two groups?
    - if one or the other group cuts on the variable we sync it becomes apparent in the sync plot
- is the plot that does a relative bin-by-bin comparison of the event counts in the bottom shifted up or down a bit?
    - this indicates that the two groups select different number of objects.
      If the normalized distributions match in the main plot, look more carefully either the first or the last bin: there must be some kind of excess of events by some group.
- do the distributions match, but not quite exactly?
    - if the variables are plotted for objects that depend on the cleaning (electrons, taus, jets), then you need to take into account this effect when looking at the plots
- if only the positive range is filled, then it's likely that the absolute value is taken before filling the sync tree
- if the distributions don't look nothing alike, then it's a major pitfall that needs to be sorted out

However, these plots tell only half-truths: the two groups may select completely different object at times but the overall distribution of object-level variables still remain the same either because the variables naturally follow the same trends or because number of such cases is small relative to the sample size.
This is where `compare_sync_objects.py` comes into play.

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
  -n Group1 Group3 Group2 \
  -T -v -f \
  -o ~/path/to/results \
  -t syncTree_2lSS_SR 2lSS_Fake syncTree_WZctrl_SR syncTree_ttWctrl_SR syncTree_ttZctrl_SR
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
Note that there is no upper limit on how many sync Ntuples you want to perform the synchronization on; the minimum number of input files is obviously two.

The tables are generated in two or three file formats:
- `.txt` files are humand-readable tables
- `.csv` are tables in CSV (comma-separated value) format
- `.xls` are Excel tables which are produced only if `unoconv` program is installed

It should be noted that this script is self-sufficient and requires the following prerequisites:
- `pyROOT`
- `prettytable` module
- `unoconv` program (optional)

The program works on any platform as long as those two (or three) requirements are satisfied.
The first two requirements are automatically satisfied in any (recent) CMSSW release.

### Analyzing the sync tables

The command produces 5 types of files as a result:

1. `cross_Group1.*`, `cross_Group2.*`, `cross_Group3.*` etc shows how many events in one channel & region are shared by another channel & region of the same group.
You don't want to see any overlaps between two different SRs and between fake/flip AR and SR of the same channel.
So, this table serves as a cross-check for mutual exclusivity of the SRs, and SRs and fake/flip ARs of the same channel.

    Example 1.1: `cross_Group1.txt`

    ```
    +------------+---------+-----------+-----------+------------+------------+
    |   Group1   | 2lSS_SR | 2lSS_Fake | WZctrl_SR | ttWctrl_SR | ttZctrl_SR |
    +------------+---------+-----------+-----------+------------+------------+
    |  2lSS_SR   |   463   |     0     |     0     |     0      |     0      |
    |   3l_SR    |    0    |    157    |     0     |     0      |     0      |
    | WZctrl_SR  |    0    |     0     |     9     |     0      |     2      |
    | ttWctrl_SR |    0    |     0     |     0     |     79     |     0      |
    | ttZctrl_SR |    0    |     0     |     2     |     0      |     43     |
    +------------+---------+-----------+-----------+------------+------------+
    ```
    According to this table `Group1` has 9 events in the SR of WZ CR, and 2 from those events also enter the SR of ttZ CR.
    This is a bad sign because the SRs of two different channels should not overlap.

    Example 1.2: `cross_Group2.txt`

    ```
    +------------+---------+-----------+-----------+------------+------------+
    |   Group2   | 2lSS_SR | 2lSS_Fake | WZctrl_SR | ttWctrl_SR | ttZctrl_SR |
    +------------+---------+-----------+-----------+------------+------------+
    |  2lSS_SR   |   453   |     10    |     0     |     0      |     0      |
    | 2lSS_Fake  |    10   |    167    |     1     |     0      |     0      |
    | WZctrl_SR  |    0    |     1     |     14    |     0      |     0      |
    | ttWctrl_SR |    0    |     0     |     0     |     79     |     0      |
    | ttZctrl_SR |    0    |     0     |     0     |     0      |     43     |
    +------------+---------+-----------+-----------+------------+------------+
    ```
    Here we see that `Group2` has selected 167 events in the fake AR of 2lSS channel.
    However, 10 events from this region also enter the SR of the same channel, which is wrong.
    There is 1 event selected in both the fake AR of 2lSS channel and SR of WZ CR, which is actually fine.
    Some minor overlaps between the SR of one channel and AR of another channel are expected and acceptable.

2. Files `cross_Group1_Group2.*`, `cross_Group2_Group3.*`, `cross_Group1_Group3.*` show the overlaps of all channels and regions common between the two groups.
The tables don't tell who has implemented the event selection incorrectly, but they tell that some kind of event migration is going on between the two groups.

    Example 2.1:
    ```
    +-----------------+---------+-----------+-----------+------------+------------+------+-------+
    | Group1 v Group2 | 2lSS_SR | 2lSS_Fake | WZctrl_SR | ttWctrl_SR | ttZctrl_SR | none | total |
    +-----------------+---------+-----------+-----------+------------+------------+------+-------+
    |    2lSS_SR      |   433   |     2     |     0     |     0      |     0      |  18  |  453  |
    |   2lSS_Fake     |    0    |    142    |     0     |     0      |     0      |  25  |  167  |
    |   WZctrl_SR     |    0    |     0     |     5     |     0      |     0      |  2   |   7   |
    |   ttWctrl_SR    |    11   |     1     |     0     |     70     |     0      |  5   |   87  |
    |   ttZctrl_SR    |    2    |     0     |     0     |     0      |     0      |  5   |    7  |
    |      none       |    17   |     12    |     4     |     9      |     43     |  x   |   76  |
    |     total       |   463   |    157    |     9     |     79     |     43     |  62  |   x   |
    +-----------------+---------+-----------+-----------+------------+------------+------+-------+
    ```

    Here rows (columns) correspond to channels & regions by `Group2` (`Group1`).
    - the same 433 events are selected in 2lSS SR by both Group1 and Group2
    - 11 events selected in 2lSS SR by `Group1` are actually selected in ttW SR by `Group2`
    - 2 events selected in 2lSS SR by `Group2` are actually selected in 2lSS fake AR by `Group2`
    - etc etc
    - `none` means that the events selected in one category by one group are not selected at all by some other group

3. For each cell in tables 1. are text files containing the RLE numbers of these events:
    - `cross_rle_Group1_syncTree_2lSS_SR_syncTree_2lSS_SR.txt`
    - `cross_rle_Group1_syncTree_2lSS_SR_syncTree_2lSS_Fake.txt`
    - `cross_rle_Group1_syncTree_2lSS_SR_syncTree_WZctrl_SR.txt`
    - ...
    - `cross_rle_Group3_syncTree_ttZctrl_SR_syncTree_ttZctrl_SR.txt`

4. `table_syncTree_$CHANNEL_$REGION.txt` shows the same information as 2. but it compares multiple groups at once.
    This is extremely useful when multiple groups have covered the same channel and SR -- easier to see who to "blame".

    Example 4.1: `table_syncTree_2lSS_SR.txt`

```
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |     syncTree_2lSS_SR     | none | Group2 | Group3 | Group1 | Group2 & Group3 | Group1 & Group2 | Group1 & Group3 | total |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |          Group2          |      |        |   19   |   20   |                 |                 |        19       |  453  |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |          Group3          |      |   24   |        |   1    |                 |        0        |                 |  458  |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |          Group1          |      |   30   |   6    |        |        6        |                 |                 |  463  |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |     Group2 & Group3      | 434  |        |        |   1    |                 |                 |                 |       |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |     Group1 & Group2      | 433  |        |   0    |        |                 |                 |                 |       |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    |     Group1 & Group3      | 457  |   24   |        |        |                 |                 |                 |       |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
    | Group1 & Group2 & Group3 | 433  |        |        |        |                 |                 |                 |       |
    +--------------------------+------+--------+--------+--------+-----------------+-----------------+-----------------+-------+
```
Explanation:
- the same 433 events are selected by `Group1`, `Group2` and `Group3`
- `Group1` and `Group3` select the same 457 events but 24 of those events are rejected by `Group2`
- `Group2` and `Group3` select the same 434 events but 1 of those events are rejected by `Group1`
- `Group1` selects
    - 30 events that are rejected by `Group2`
    - 6 events that are rejected by `Group2` and `Group3`
- `Group2` selects
    - 20 events that are rejected by `Group1`
    - 19 events that are rejected by `Group1` and `Group3`
- `Group3` selects
    - 1 event that is rejected by `Group1`
    - 24 events that are rejected by `Group2`
- conclusion: `Group1` and `Group3` agree the most and `Group2` has some catch up to do. Although in practice there have been instances where the group that disagreed the most was actually right...

5. For each filled cell in tables 4. there are files containing with the corresponding RLE numbers:

    - `syncTree_2lSS_SR_Group1_Group2_Group3_select.txt`
    - `syncTree_2lSS_SR_Group1_Group2_select_Group3_reject.txt`
    - `syncTree_2lSS_SR_Group1_Group2_select.txt`
    - `syncTree_2lSS_SR_Group1_Group3_select_Group2_reject.txt`
    - `syncTree_2lSS_SR_Group1_Group3_select.txt`
    - `syncTree_2lSS_SR_Group1_select_Group2_Group3_reject.txt`
    - `syncTree_2lSS_SR_Group1_select_Group2_reject.txt`
    - `syncTree_2lSS_SR_Group1_select_Group3_reject.txt`
    - `syncTree_2lSS_SR_Group2_Group3_select_Group1_reject.txt`
    - `syncTree_2lSS_SR_Group2_Group3_select.txt`
    - `syncTree_2lSS_SR_Group2_select_Group1_Group3_reject.txt`
    - `syncTree_2lSS_SR_Group2_select_Group1_reject.txt`
    - `syncTree_2lSS_SR_Group2_select_Group3_reject.txt`
    - `syncTree_2lSS_SR_Group3_select_Group1_Group2_reject.txt`
    - `syncTree_2lSS_SR_Group3_select_Group1_reject.txt`
    - `syncTree_2lSS_SR_Group3_select_Group2_reject.txt`

### Further action

What can be done with all this information:
- fix our code if we see an overlap between the same SRs or between the SR and fake/flip AR of the same channel
- send the RLE numbers (`syncTree_$CHANNEL_$REGION_Tallinn_select_*_reject.txt`) that the other group rejects but we select in the same channel & region
- figure out why we reject the events that the other group selects

The last point can be executed in an automatic way:

```bash
./test/tthSyncNtuple.py \
  -e 2017 -v 2018Nov07_debug -O -o sync_Tallinn_v30.root \
  -S "~/path/to/results/%s_Group1_Group2_select_Tallinn_reject.txt" \
  -D -c 2lss ttWctrl ttZctrl WZctrl
```
The new options are:
  - `-S` basically tells each analysis job where the RLE numbers are ('`%s`' is placeholder for the tree name)
  - `-D` enables debugging messages in each analysis job
  - `-c` lists the channels (to save time on waiting)

Note that this command won't produce any sync Ntuples because the jobs are run on events that we reject but other groups (`Group1` and `Group2` in this example) reject.
The important output of this command are actually the log files, which include the cutflow table and detailed information about each event (only if `-D` flag is supplied).