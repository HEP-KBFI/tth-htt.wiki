#### Table of contents

* [Ntuple production](#ntuple-production)
    * [Preparing CMSSW area](#preparing-cmssw-area)
    * [Preparing grid proxy](#preparing-grid-proxy)
    * [Submitting the jobs](#submitting-the-jobs)
        * [2016](#submitting-the-jobs-2016)
        * [2017](#submitting-the-jobs-2017)
        * [2018](#submitting-the-jobs-2018)
        * [HH samples](#submitting-the-jobs-hh-samples)
    * [Monitoring & resubmission](#monitoring-and-resubmission)
        * [First course of action](#first-course-of-action)
        * [Resubmission](#resubmission)
        * [Monitoring](#monitoring)
        * [Failures](#failures)
* [Post-production](#post-production)
    * [Before post-processing](#before-post-processing)
        * [Generate meta-dictionaries](#generate-meta-dictionaries)
        * [Generate sample-dictionaries](#generate-sample-dictionaries)
        * [Obtain PU distributions in MC](#obtain-pu-distributions-in-mc)
        * [Run post-production](#run-post-production)
    * [After post-processing](#after-post-processing)
        * [Generate sample-dictionaries](#generate-sample-dictionaries-2)
        * [Obtain denominators of non-resonant GGF HH samples](#obtain-denominators-of-non-resonant-ggf-hh-samples)
        * [Run skimming](#run-skimming)
    * [After skimming](#after-skimming)
        * [Obtain event filter files for MEM](#obtain-event-filter-files-for-mem)
        * [Run MEM](#run-mem)
        * [Generate sample-dictionaries](#generate-sample-dictionaries-3)


<a name="ntuple-production"/>

# Ntuple production

<a name="preparing-cmssw-area"/>

## Preparing CMSSW area

The CRAB submission should be done in a clean environment.
If you have more packages (e.g. ttH packages) in your CMSSW area, it would increase the job payload which will slow down the job (re)submission substantially.
The jobs might never be submitted if the payload (which is the collection of all binary and data files in your CMSSW area) exceeds 100MB.

Dedicated CMSSW area in CRAB submission ensures that the jobs are submitted with the intended state of the CMSSW software.

```bash
# source exactly in this order
source /cvmfs/cms.cern.ch/crab3/crab.sh
# on SL6 (deprecated)
#source /cvmfs/grid.cern.ch/emi-ui-3.17.1-1_sl6v2/etc/profile.d/setup-ui-example.sh
# on Centos7:
source /cvmfs/grid.cern.ch/centos7-umd4-ui-4.0.3-1_191003/etc/profile.d/setup-c7-ui-example.sh
source /cvmfs/cms.cern.ch/cmsset_default.sh

# create a dedicated CMSSW area to submit the jobs
mkdir ~/submission_area
cd $_
cmsrel CMSSW_10_2_10
cd $_/src/
cmsenv

# pull our NanoAOD fork
git init
git config core.sparseCheckout true
echo -e 'PhysicsTools/NanoAOD/*\nDataFormats/MuonDetId/*\nRecoTauTag/RecoTau/*\n' > .git/info/sparse-checkout
git remote add origin https://github.com/HEP-KBFI/cmssw.git
git fetch origin
git checkout production_legacy_v3
git pull

# important
git clone -b production_legacy_v5 https://github.com/HEP-KBFI/tth-nanoAOD $CMSSW_BASE/src/tthAnalysis/NanoAOD

# compile
cd $CMSSW_BASE/src
scram b -j 8
```

<a name="preparing-grid-proxy"/>

## Preparing grid proxy

When creating the grid proxy, make sure that you keep it open for a long time so you don't have to rerun the same command multiple times to keep it open:
```bash
voms-proxy-init -voms cms -valid 192:00
```
By default the proxy would be open 24 hours (I think), but the above command keeps it open for 192 hours.
If the proxy dies, then all your jobs die (including the idling ones).

To test if you can write to Tallinn servers via grid proxy, run:
```
crab checkwrite --site=T2_EE_Estonia
```
You should see "success" or something to that effect on your screen.

<a name="submitting-the-jobs"/>

## Submitting the jobs

Before you submit anything, create `~/crab_projects`:

```bash
mkdir ~/crab_projects
```

The job submission is done with `launchall_nanoaod.sh` script.
Even though the script is globally available, it assumes that it's executed in:

```bash
cd $CMSSW_BASE/src/tthAnalysis/NanoAOD
```

The script is sort-of interactive as it might ask the following questions:
```
Sure you want to run NanoAOD production on samples defined in ...? [y/N]
Sure you want to generate config file: ...? [y/N]
Submitting jobs? [y/N]
```
These questions serve as the final frontier before the jobs are submitted.
If you don't spot any problems with the generation of the config files, just press `y` character and the script proceeds.

Here's what the script does:
- guesses the list of datasets based on the command line arguments.
  No guess is made if the user has provided the list explicitly with `-f` option;
- generates NanoAOD configuration files based on the command line arguments.
  Multiple MiniAOD production campaigns need to be distinguished with the `-e <era>` option.
  Different MiniAOD types (data, FullSim MC, FastSim MC) determined with `-j <type>` option also imply different NanoAOD configuration.
  When running on data, golden JSON is automatically applied.
  There are also more options like:
    - `-t` to set the number of processing threads (defaults to single thread);
    - `-p` to publish the datasets (defaults no publication);
    - `-T` to skim events by OR of all HLT paths needed by the analysis (default no skimming);
    - `-r` to modify logging frequency (defaults to once per 1000 events);
    - `-n` to change the number of events produced by a CRAB job (defaults to 100'000 events);
    - `-v` to give a specific name to the CRAB tasks (defaults to `era_date`).

  All default values are suitable for NanoAOD production on the grid, so there's no need to change them.
- generates configuration files in case there's a dataset that has at least one file block containing more than 100'000 luminosity blocks.
  These kind of datasets cannot be processed with the `EventAwareLumiBased` option -- CRAB servers automatically refuse to submit them, only `FileBased` splitting option possible.
  However, some of these datasets may contain too large files and cannot be processed in a single CRAB job without exceeding the default time limit of 21h 55mins.
  To overcome that, multiple configuration files need to be generated to process one MiniAOD file in multiple jobs.
  For instance, if a CRAB job processes 100'000 but the largest file in the dataset has 250'000 events, three configuration files are generated, where the first one processes the first 100'000 events, the second one 100'000th to 200'000th event and the third one 200'000th to 250'000th event;
- checks if the grid proxy is open long enough;
- submits the job, one dataset at a time.

Notice that in some cases `-s` option may be used.
This option is there to give the generated NanoAOD configuration file a different name, so that they wouldn't be overwritten by the next command.

The submission alone may take a few hours.
Unfortunately, it's not possible to redirect the screen output to a file because CRAB server might ask you the password to your grid certificate interactively (even though you had entered the password recently when opening the grid proxy).

The CRAB log files will be stored in the subdirectories of `~/crab_projects`.

<a name="submitting-the-jobs-2016"/>

### 2016

```bash
# to submit data
launchall_nanoaod.sh -f test/datasets/txt/datasets_data_2016_17Jul18.txt -j data -e 2016v3
# to submit MC
launchall_nanoaod.sh -j mc -e 2016v3
```

<a name="submitting-the-jobs-2017"/>

### 2017

```bash
# to submit data
launchall_nanoaod.sh -f test/datasets/txt/datasets_data_2017_31Mar18.txt -j data -e 2017v2
# to submit MC
launchall_nanoaod.sh -j mc -e 2017v2
```

<a name="submitting-the-jobs-2018"/>

### 2018

```bash
# to submit data, runs A, B, C
launchall_nanoaod.sh -f test/datasets/txt/datasets_data_2018_17Sep18.txt -j data -e 2018
# to submit data, run D
launchall_nanoaod.sh -f test/datasets/txt/datasets_data_2018_17Sep18.txt -j data -e 2018prompt
# to submit MC:
launchall_nanoaod.sh -j mc -e 2018
```

<a name="submitting-the-jobs-hh-samples"/>

### HH samples

We want to process fewer number of events in NanoAOD Ntuples because later analyzing them will become a problem if the Ntuples contain too many events.

```bash
# to submit HH multilepton samples (no 2018)
launchall_nanoaod.sh -f test/datasets/txt/datasets_hh_multilepton_mc_2016_RunIISummer16MiniAODv3.txt -j mc -e 2016v3 -n 50000 -s hh_multilepton
launchall_nanoaod.sh -f test/datasets/txt/datasets_hh_multilepton_mc_2017_RunIIFall17MiniAODv2.txt -j mc -e 2017v2 -n 50000 -s hh_multilepton
# to submit HH bbww samples
launchall_nanoaod.sh -f test/datasets/txt/datasets_hh_bbww_mc_2016_RunIISummer16MiniAODv3.txt -j mc -e 2016v3 -n 50000 -s hh_bbww
launchall_nanoaod.sh -f test/datasets/txt/datasets_hh_bbww_mc_2017_RunIIFall17MiniAODv2.txt -j mc -e 2017v2 -n 50000 -s hh_bbww
launchall_nanoaod.sh -f test/datasets/txt/datasets_hh_bbww_mc_2018_RunIIAutumn18MiniAOD.txt -j mc -e 2018 -n 50000 -s hh_bbww
```

<a name="monitoring-and-resubmission"/>

## Monitoring & resubmission

In the examples below it is assumed that 2017v2 jobs are submitted on May 31st.

<a name="first-course-of-action"/>

### First course of action

First, you have to make sure that all jobs have been submitted and that there are no errors.
The easiest way is to loop over the subdirectories in your `~/crab_projects` area and run `crab status` on them like so:

```bash
for d in ~/crab_projects/crab_2017v2_2019May31_*; do crab status -d $d; done
```

You may want to dump it to a file so because running `crab status` hundreds of times may take a while:
```
for d in ~/crab_projects/crab_2017v2_2019May31_*; do crab status -d $d; done &> crab_status.log
```

<a name="resubmission"/>

### Resubmission

Initially, you want to wait for some jobs to fail before you can resubmit them.
Once the Ntuple production gets going, you can resubmit them automatically like so:
```
while true; do for d in ~/crab_projects/crab_2017v2_2019May31_*; do crab_resubmit.sh -d $d; done; echo "Sleeping for 86400 seconds"; echo `date`; sleep 86400; done
```
The one-liner automatically resubmits all failed jobs every 24 hours.

<a name="monitoring"/>

### Monitoring

There are currently two web site available for monitoring:
- http://dashb-cms-job.cern.ch/dashboard/templates/task-analysis
- https://monit-grafana.cern.ch/d/cmsTMGlobal/cms-tasks-monitoring-globalview

The first one will be deprecated very soon.
Also, it doesn't display all CRAB tasks for some reason.

The second website is what we're supposed to migrate over to.
Unfortunately, the website doesn't provide a pie chart summarizing the progress of all CRAB tasks.
For this purpose we have a script that generates the pie chart by parsing the CRAB log files locally:
```bash
plot_crab_status.py -i ~/crab_projects -p crab_2017v2_2019May31_.* -o pie.png
```

Example (production of 193 data & MC datasets, roughly 4.8 billion events):

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/pie.png)

<a name="failures"/>

### Failures

At the time of writing this text, there should be no obvious problems with the NanoAOD software, except for [this issue](https://github.com/cms-sw/cmssw/issues/26954) where the 900th event in the MiniAOD file triggers a 500MB jump in memory consumption, probably due to "poor clustering" of this event.
There are no workaround to this problem, unless maybe increasing the memory limit of the CRAB jobs.

Unfortunately, it's not possible to distinguish genuine memory overconsumption from "fake" overconsumption: the jobs may fail due to poor network conditions (or due to poor implementation of gsiftp/xrd protocol) that may cause a temporary spike in memory consumption.
This in turn causes the job to exit with error code that corresponds to memory overconsumption instead of code that stands for file reading errors.
The same argument applies to jobs that fail due to segmentation violation.
The argument is supported by the fact that the errors are not reproducable interactively, the error logs oftentimes show warnings about network connection and that the jobs that have been resubmitted repeatedly have eventually succeeded.

The main reason why the jobs are idling and why many of them fail is because the datasets are replicated on a very few number of tier-2 (or lower) sites where CRAB jobs can run.
The only "solution" is to wait for the datasets to be replicated on more sites, which will increase the probability for the jobs to start and finish successfully.

Raising the memory limit on CRAB jobs should be used as a last resort, eg. when most of the jobs have run at least once and failed due to genuinely hitting the memory cap.
When the memory limit is raised, it significantly decreases the probability (or outright set it to zero) for the jobs to even start because there are very limited number of sites that can allocate more than 2000MB per job.
Combined with limited availability of the datasets and the fact that it's not possible to turn off the locality option via CRAB commands, it follows that the number of cores in the job must be increased as well.

<a name="post-production"/>

# Post-production

The full analysis software is needed to run post-production due to complicated dependencies.
[Here](https://twiki.cern.ch/twiki/bin/viewauth/CMS/TTHtautauFor13TeV-Tallinn) are the instruction of setting up the rest of the software.

**NB!** Different CMSSW area should be used than what was used to submit CRAB jobs, especially if the CRAB jobs are still running.

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/ntuple_postproduction.png)

<a name="before-post-processing"/>

## Before post-processing

<a name="generate-meta-dictionaries"/>

### Generate meta-dictionaries

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/meta_dict_data.png)

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/meta_dict_mc.png)

<a name="generate-sample-dictionaries"/>

### Generate sample-dictionaries

TBD.

<a name="obtain-pu-distributions-in-mc"/>

### Obtain PU distributions in MC

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/pu_hist.png)

<a name="run-post-production"/>

### Run post-production

TBD.

<a name="after-post-processing"/>

## After post-processing

<a name="generate-sample-dictionaries-2"/>

### Generate sample-dictionaries

TBD.

<a name="obtain-denominators-of-non-resonant-ggf-hh-samples"/>

### Obtain denominators of non-resonant GGF HH samples

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/denom_hist.png)

<a name="run-skimming"/>

### Run skimming

TBD.

<a name="after-skimming"/>

## After skimming

TBD.

<a name="obtain-event-filter-files-for-mem"/>

### Obtain event filter files for MEM

![](https://raw.githubusercontent.com/wiki/HEP-KBFI/tth-htt/figures/mem_filter.png)

<a name="run-mem"/>

### Run MEM

TBD.

<a name="generate-sample-dictionaries-3"/>

### Generate sample-dictionaries

TBD.
