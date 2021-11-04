### Set up your environment
```bash
source /cvmfs/cms.cern.ch/cmsset_default.sh
cmsrel CMSSW_10_0_5
cd $_/src
cmsenv
```

### Set up Delphes
```bash
cd $HOME/somedirectory
git clone --depth 1 --branch 3.5.0 git@github.com:delphes/delphes.git
cd delphes
./configure
sed -i -e 's/c++0x/c++1y/g' Makefile # change the compiler
make -j8 # build
```

### Run Delphes

With an average of 50 pileup interactions per event using CMS Run 1 (?) configuration:
```bash
rm -f output.root # otherwise the next line produces an error if the file exists
./DelphesCMSFWLite cards/delphes_card_CMS_PileUp.tcl output.root input.root
```

`input.root` can be any ROOT file in CMS data tier format that stores `std::vector<reco::GenParticle>` (and possibly `std::vector<pat::PackedGenParticle>`), such as `GEN`, `GEN-SIM`, `AODSIM` or `MINIAODSIM`.
The `DelphesCMSFWLite` command can be cancelled at any time.
Whatever has been processed during the execution will be saved to an Ntuple called `output.root`.

### Customization

Decrease the jet cone radius from 0.5 to 0.4:
```bash
sed -i -e 's/set ParameterR 0.5/set ParameterR 0.4/g' cards/delphes_card_CMS_PileUp.tcl
```

Decrease the average number of PU interactions from 50 to 32 (corresponding to 69.2 mb minimum bias cross section, see [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/LumiPublicResults)):
```bash
sed -i -e 's/set MeanPileUp 50/set MeanPileUp 32/g' cards/delphes_card_CMS_PileUp.tcl
```