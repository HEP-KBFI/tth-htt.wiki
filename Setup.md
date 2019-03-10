Clone this repository into `$CMSSW_BASE/src/tthAnalysis/HiggsToTauTau`, i.e.
```bash
git clone git@github.com:HEP-KBFI/tth-htt.git $CMSSW_BASE/src/tthAnalysis/HiggsToTauTau
```
### Dependencies

One needs to install `ClassicSVfit` and its dependency `SVfitTF` in order to compile the whole project; do
```bash
git clone https://github.com/veelken/ClassicSVfit $CMSSW_BASE/src/TauAnalysis/ClassicSVfit
git clone https://github.com/veelken/SVfitTF      $CMSSW_BASE/src/TauAnalysis/SVfitTF
```

Set up your CMSSW working environment and do `scram b -j8` in `$CMSSW_BASE/src`.