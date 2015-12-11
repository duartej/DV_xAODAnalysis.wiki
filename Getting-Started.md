### Standalone mode: RootCore/EventLoop 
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
Populate the `analyses` list variable with your favorite analyses, give some input files and run it!
   ```bash
   $ runDVAna configfile.py

   ```
### Athena mode: AthAnalysisBase
