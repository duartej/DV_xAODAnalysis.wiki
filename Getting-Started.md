The `DV_xAODAnalysis` package can be used both within the athena framework (using the AthAnalysisBase setups) and as standalone (using the RootCore setups and the EventLoop framework). 

### Standalone mode: RootCore/EventLoop 
The `DV_xAODAnalysis` package in standalone mode requires the use of an own infrastructure to run. This infrastructure (framework) is located in the __DVEventLoopCore__ sub-package and includes the executable to run the jobs, __runDVAna__. The framework mimics the athena's mechanism to configure the job using also a python script, although simplest than in the athena-mode case, and also the ability to deal and share the tools and cuts. The configuration python script (see [an example here](https://github.com/duartej/DV_xAODAnalysis/blob/master/cfgtest.py)) has to be populated with the algorithms (classes inside the sub-package __DVAnalyses__) to be run, and other fine-tune configurable if needed, and feed this configuration to the __runDVAna__ executable.

1. First time setup. Start from a fresh shell on lxplus:
    ```bash
    $ setupATLAS
    $ cd $TEST_AREA
    # download the package
    $ git clone https://github.com/duartej/DV_xAODAnalysis.git
    # setup the RootCore package, (you can find last available version on rcsetup -r)
    $ lsetup 'rcsetup Base,2.3.36'   
    $ rc find_packages
    # python setup (provisional)
    $ source DV_xAODAnalysis/setupCXXFLAGS.sh
    # build
    $ rc compile

    ```
2. Setup for each new session. From a fresh shell go to the $TEST_AREA directory and
    ```bash
    $ setupATLAS 
    $ lsetup 'rcsetup'
   
    ```
    This will setup the environment using the last used setup in that folder.
3. Every time you change some code, you should compile the (sub-)package you changed, or you can compile all the packages (sometimes needed because of dependencies)
    ```bash
    # Compile one sub-package, DV_xAODAnalysis/DVCuts for instance
    $ rc compile_pkg DVCuts
    # Compile all the packages, 
    $ rc compile
    # PROVISIONAL NOTE: if you need to compile the DV_xAODAnalysis/DVEventLoopCore, 
    #       you should setup some extra flags, use the script provided by the package
    $ source DV_xAODAnalysis/setupCXXFLAGS.sh   

    ```
4. Run the code: __runDVAna__ The executable needs a configuration python file populated with some variables, use the -h option of the executable to see the available variables.
    ```bash 
    # Go to a working directory (don't work in the repository folder!)
    $ cd $WORKING_FOLDER
    $ runDVAna -h
usage: runDVAna CONFIGFILE [OPTIONS]

Performs an standalone analysis using the DV_xAODAnalysis framework.
The mandatory CONFIGFILE argument is a standard python file used to
configure the analysis job. Valid configurables are: 
 * analyses      : the name of the analysis to be scheduled [list(str)]
 * filesinput    : the list of the files, being the key  the sample name [dict(str:list(str))]
 * outputFilename: the name of the output filename [str]
 * evtMax        : number of events to be processed [int]
 * skipEvts      : number of events to be skipped before start processing [int]

OPTIONS:
    -h  show this help and exit 
```
Populate the `analyses` list variable with your favorite analyses, give some input files and run it!
   ```bash
   $ runDVAna configfile.py

   ```
   __If you get some error related with the inability to find the `configfile.py` file, please report it to me (jorge.duarte.campderros< >cern.ch). Meanwhile, a workaround is provided, assuming your `configfile.py` is located in $RUNFOLDER path:__
   ```bash
   # in a bash terminal (please, look elsewhere for the equivalence on a different terminal flavor)
   export PYTHONPATH=$PYTHONPATH:$RUNFOLDER
   ```

### Athena mode: AthAnalysisBase
The use of the package within the athena framework allows to make use of the athena infrastructure, a plethora of tools and utilities plus the mechanisms of athena to run a job using an python script, the `jobOptions`, to configure the job. The analyses to be run should be added in the main sequence (see [Atlas software tutorial](https://twiki.cern.ch/twiki/bin/view/AtlasComputing/SoftwareTutorialxAODAnalysisInAthena) to an introduction to athena framework, or [this jobOption example]()), and the tools/cuts of the `DV_xAODAnalysis` package should be instantiated and configured in the `jobOptions`, as an usual athena tool.

1. First time setup. Start from a fresh shell on lxplus:
    ```bash
    $ setupATLAS
    $ cd $TEST_AREA
    # download the package
    $ git clone https://github.com/duartej/DV_xAODAnalysis.git
    # setup the AhtAnalysis package, (you can find last available version on rcsetup -r)
    $ lsetup 'asetup AthAnalysisBase,2.3.36,here'   
    # build the subpackages, for each subpackage SUBPKG in DVCuts, DVTools, DVAnalyses
    $ cd $SUBPKG/cmt
    $ cmt config && cmt make -j8

    ```
2. Setup for each new session. From a fresh shell go to the $TEST_AREA directory and
    ```bash
    $ setupATLAS 
    $ lsetup 'rcsetup'
   
    ```
    This will setup the environment using the last used setup in that folder.
3. Every time you change some code, you should compile the (sub-)package you changed, or you can compile all the packages (sometimes needed because of dependencies)
    ```bash
    # Compile one sub-package, DV_xAODAnalysis/DVCuts for instance
    $cd DVCuts/cmt 
    make -j8 
    ```

4. Prepare a `jobOptions.py` and schedule in the top sequence the DV analysis algorithms you want to run and/or associated to the `ToolSvc` the tools/cuts you want to use. As example, we are going to perform the __TrkBasicPlots__ analysis which uses the cut __DVCuts__
   ```python
    #!/usr/bin/env python
    # --------------------------------------------------------------
    # Example jobOption.py file to feed athena.py using algorithms
    # and tools/cuts of the DV_xAODAnalysis package
    # --------------------------------------------------------------

    # read athena pool xAOD files
    import AthenaPoolCnvSvc.ReadAthenaPool
    # the input files
    import glob   
    svcMgr.EventSelector.InputCollections=[ "thexAODInputFile.root" ]

    # handler for the main sequence
    algseq = CfgMgr.AthSequencer("AthAlgSeq")

    # including the tools /cuts needed by the algorithm, and configuring them
    ToolSvc += CfgMgr.DV__EventCuts("EventCuts",useGRL=False,checkTriggers=False)

    # Including our algorithms
    from DVAnalyses.DVAnalysesConf import DV__TrkBasicPlots
    algseq += DV__TrkBasicPlots("TrkBasicPlots")

    # histogram output service
    svcMgr += CfgMgr.THistSvc()
    svcMgr.THistSvc.Output += ["TrkBasicPlots DATAFILE='trkbasichistos.root' OPT='RECREATE'"]
   ```

5. Run it! Use the previous `jobOptions` to feed the `athena.py` executable
   ```bash
   $ athena.py jobOptions.py 2>&1 | tee logout.out

   ```
