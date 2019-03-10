# HDFS

(what is it all about)

## HDFS python module

(examples)

## HDFS plugin

Since FUSE appears to be buggy, accessing files via /hdfs mountpoint is really slow (especially when a given folder contains thousands of files).
One of the (viable) solutions is to build the HDFS plugin ourselves because CMSSW stack doesn't ship ROOT with HDFS support.
This can be done by executing the following command which builds the plugin and sets necessary environment variables to access any file via the HDFS protocol:

```bash
source $CMSSW_BASE/src/tthAnalysis/HiggsToTauTau/misc/set_env.sh
```
The files residing on /hdfs can be read via
```c++
TFile * f = TFile::Open("hdfs:///your/desired/path");
```
anywhere. NB! The plugin does not support writing via this protocol.

(Description of why the plugin is deprecated.)