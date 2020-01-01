#### Table of contents

* [Setting up combine](#setting-up-combine)
    * [For auxiliary measurements](#for-auxiliary-measurements)
    * [For analysis post-fits](#for-analysis-post-fits)

For the complete set of instructions, visit: https://twiki.cern.ch/twiki/bin/viewauth/CMS/TTHtautauFor13TeV-Tallinn

<a name="setting-up-combine"/>

## Setting up combine

You need to install the CombineHarvester package by following [these](https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/#setting-up-the-environment-and-installation) and [these](https://github.com/cms-analysis/CombineHarvester) instructions.

<a name="for-auxiliary-measurements"/>

### For auxiliary measurements

```bash
# open up a new shell session

cmsrel CMSSW_10_2_13
cd $_/src
cmsenv
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit

# IMPORTANT: Checkout the recommended tag on the link above
cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v8.0.1

git clone https://github.com/cms-analysis/CombineHarvester $CMSSW_BASE/src/CombineHarvester

cd $CMSSW_BASE/src
scram b clean -j8 && scram b -j8
```

<a name="for-analysis-post-fits"/>

### For analysis post-fits

```bash
# open up a new shell session

cmsrel CMSSW_8_1_0
cd $_/src
cmsenv
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit

# IMPORTANT: Checkout the recommended tag on the link above
cd $CMSSW_BASE/src/HiggsAnalysis/CombinedLimit
git fetch origin
git checkout v7.0.13

git clone https://github.com/HEP-KBFI/CombineHarvester $CMSSW_BASE/src/CombineHarvester

cd $CMSSW_BASE/src
scram b clean -j8 && scram b -j8
```