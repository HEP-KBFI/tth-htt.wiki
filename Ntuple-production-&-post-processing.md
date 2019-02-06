# Ntuple production

Submit the jobs that Ntupelizes the MINIAOD files:
```bash
voms-proxy-init -voms cms -valid 120:00
cd $CMSSW_BASE/src/tthAnalysis/NanoAOD
./test/launchall.sh -e $ERA -f test/datasets_$TYPE_$ERA.txt \
  -D test/nano_cfg_data_$ERA.py -M test/nano_cfg_mc_$ERA.py \
  -v $VERSION
```

Resubmit failed jobs with:
```bash
for d in ~/crab_projects/${VERSION}*; do crab resubmit -d $d; done
```

# Post-processing

First, create the meta-dictionary (`python/samples/metaDict_$ERA_$TYPE.py`):
```bash
voms-proxy-init -voms cms -valid 12:00
cd $CMSSW_BASE/src/tthAnalysis/HiggsToTauTau
echo "/hdfs/cms/store/user/${CERN_USER_NAME}/$VERSION" >> python/samples/sampleLocations_$ERA.txt
find_samples.py -V -i ../NanoAOD/test/datasets_$TYPE_$ERA.txt \
  -s ../NanoAOD/test/datasets_sum_$ERA.txt -m python/samples/metaDict_$ERA_$TYPE.py \
  -c python/samples/sampleLocations_$ERA.txt
```

Then generate the sample dictionary (`python/samples/tthAnalyzeSamples_$ERA_nanoAOD.py`):
```bash
create_dictionary.py -m python/samples/metaDict_$ERA.py \
  -p python/samples/sampleLocations_$ERA.txt \
  -Z zeroes.txt -z zombies.txt -N samples_$ERA -E $ERA \
  -o python/samples -g tthAnalyzeSamples_$ERA_nanoAOD.py -M
```

When post-processing MC samples, then obtain the PU distributions in them:
```bash
./test/tthPileupProfile.py -e $ERA -v $VERSION -m all -o pileup_$ERA.root
hadd -f pileup_$ERA.root data/pileup_$ERA.root \
  /hdfs/local/$USER/ttHPileupProduction/$ERA/$VERSION/pileup_$ERA.root 

hadd -f pileup_$ERA.root data/pileup_$ERA.root /hdfs/local/$USER/ttHPileupProduction/$ERA/$VERSION/pileup_$ERA.root 

mv pileup_$ERA.root data/pileup_$ERA.root 
```

Run the actual post-production:
```bash
./test/tthProdNtuple.py -e $ERA -v $VERSION -m all
```

Make the post-processed Ntuples available to the analyses via sample dictionary:
```bash
create_dictionary.py -m python/samples/metaDict_$ERA.py \
  -p python/samples/sampleLocations_$ERA_post.txt -Z zeroes.txt -z zombies.txt \
  -N samples_$ERA -E $ERA -g tthAnalyzeSamples_$ERA.py -o python/samples -M
```


