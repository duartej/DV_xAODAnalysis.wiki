# Analysis framework for Run 2 DV analysis

Dual-use framework intended for the multi-track and dilepton displaced-vertices analyses in ATLAS. The framework is able to read xAOD files, in particular samples created after a large-d0 enhanced re-tracking and a posterior vertex reconstruction (using **RPVDispVrt** athena-package). The framework can be used both in an athena-based mode (AthAnalysis) or in standalone (__RootCore__/__EventLoop__).

This package is composed by several sub-packages which can be used independently:
 * __Cuts__: classes used to filter events or some particular objects in the events 
 * __Tools__: utilities classes which are used by the algorithms to help them in performing some tasks
 * __Analyses__: algorithms used to perform an analysis. An analysis takes some data, uses some cuts to filter the data, performs some manipulations (sometimes with the help of some tools), and obtain results (histograms, tables, cutflows, ...)
 * __DVEventLoopCore__: the core classes and the main executable __runDVAna__ to build the __RootCore__/__EventLoop__ specific framework

### Quick start: standalone mode
 1. First time setup. Start from a fresh shell on lxplus:
    ```bash
    $ setupATLAS
    $ cd $TEST_AREA
    # download the package
    $ git clone https://github.com/duartej/DV_xAODAnalysis.git
    # setup the RootCore package, (you can find last available version on rcsetup -r)
    $ lsetup 'rcsetup Base,2.3.36'   
    $ rc find_packages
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
    rc compile_pkg DVCuts
    # Compile all the packages, 
    rc compile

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
Populate the `analyses` list variable with your favorite analyses, give some input files and run the analysis!
   ```bash
   $ runDVAna configfile.py

   ```
  
   
    

    
### Quick start: athena-based mode

## Documentation
 * [Getting started](wiki/Getting-Started): compilation and set-up
 * [Analysis instructions](wiki/Analysis-Instructions): how to do an analysis
 * [Package description](wiki/DV_xAODAnalysis-package-description): Software design