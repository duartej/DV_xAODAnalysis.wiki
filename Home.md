# DV_xAODAnalysis for Run 2 DV analysis

Simple framework setup to read AxAOD files produced by the **RPVDispVrt** package,
based on __RootCore/EventLoop__.

### First time setup
1.Start from a fresh shell, and do
```bash
$ setupATLAS
```
or 
```bash
$ export ATLAS_LOCAL_ROOT_BASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase
$ source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh
```
if you don't have the `setupATLAS` alias defined).

2.Check out the package from SVN 
```bash
$ svn co svn+ssh://svn.cern.ch/reps/atlasphys-susy/Physics/SUSY/Analyses/DVAnalysisUtils/DV_xAODAnalysis
$ DV_xAODAnalysis
```

3.Setup RootCore
```bash
$ cd DV_xAODAnalysis
$ rcSetup Base,2.3.28
$ rc find_packages
  ```

4.Build
```bash
$ rc compile
```

5.Run  
The job requires a file called `inputfiles.txt` which contains a list of input xAOD files, one per line.
So make this, e.g. 
```bash
$ ls [some_directory] > inputfiles.txt
$ runDVAna
```
The output should be a file histograms.root with some histograms in.

### Setup for each new session.
From a fresh shell, cd to the `DV_xAODAnalysis` directory and do
```bash
$ rcSetup
```
you need to do 
```bash 
$ rc compile
```
every time you change the code.

## Code Implementation
The idea behind the code is that there are several 
analysis "algorithms", each of which have their own 
histograms and do their own event loop,
and one or more of them can be run at a time, controlled by 
adding (or not adding) them to the vector m_analysisAlgs
in DVEventLoop.cxx::addAnalysisAlgs().
if you want to make changes, take a look at the existing "algs" 
and see if you can just add some histograms to one of them, or, 
write a new module inheriting from DVBase - just need to 
remember to also add it to LinkDef.h