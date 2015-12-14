# <img src="https://cloud.githubusercontent.com/assets/1272673/11740789/9315c210-9ffd-11e5-8cec-cc1ddd66f2e4.png" width="64">  DV_xADOAnalysis: Analysis framework for Run 2 DV analysis  

Dual-use framework intended for the multi-track and dilepton displaced-vertices analyses in ATLAS. The framework is able to read xAOD files, in particular samples created after a large-d0 enhanced re-tracking and a posterior vertex reconstruction (using **RPVDispVrt** athena-package). The framework can be used both in an athena-based mode (__AthAnalysisBase__) or in standalone (__RootCore__/__EventLoop__).

The main use-case of this framework is to run one or several `analysis` algorithms, each of them have their own histograms and do their own event loop. The framework provides also a common set of tools, cuts (and utils presumably) to be used in the analyses and which harmonize them. 

If you want to implement your own analysis, take a look at the existing `analysis` (in __Analyses__ sub-package) and try to modify a similar one to your necessities. An analysis must inherit from the `AlgBase` and you have to include some extra modifications (see [how-to implement an analysis]()). An analysis should be created either on standalone or in athena-mode, although there is nothing prevent you to create it as dual-use (there is no need to introduce extra complications to your code).

This package is composed by several sub-packages which can be used independently:
 * __Cuts__: classes used to filter events or some particular objects in the events 
 * __Tools__: utilities classes which are used by the algorithms to help them in performing some tasks
 * __Analyses__: algorithms used to perform an analysis. An analysis takes some data, uses some cuts to filter the data, performs some manipulations (sometimes with the help of some tools), and obtain results (histograms, tables, cutflows, ...)
 * __DVEventLoopCore__: the core classes and the main executable __runDVAna__ to build the __RootCore__/__EventLoop__ specific framework

The use of the package within the athena framework allows to make use of the athena infrastructure, a plethora of tools and utilities plus the mechanisms of athena to run a job using an python script, the `jobOptions`, to configure the job. The analyses to be run should be added in the main sequence (see [Atlas software tutorial](https://twiki.cern.ch/twiki/bin/view/AtlasComputing/SoftwareTutorialxAODAnalysisInAthena) to an introduction to athena framework, or [this jobOption example]()), and the tools/cuts of the `DV_xAODAnalysis` package should be instantiated and configured in the `jobOptions`, as an usual athena tool.

The `DV_xAODAnalysis` package in standalone mode requires the use of an own infrastructure to run. This infrastructure (framework) is located in the __DVEventLoopCore__ sub-package and includes the executable to run the jobs, __runDVAna__. The framework mimics the athena's mechanism to configure the job using also a python script, although simplest than in the athena-mode case, and also the ability to deal and share the tools and cuts. The configuration python script (see [an example here](https://github.com/duartej/DV_xAODAnalysis/blob/master/cfgtest.py)) has to be populated with the algorithms (classes inside the sub-package __Analyses__) to be run, and other fine-tune configurable if needed, and feed this configuration to the __runDVAna__ executable.


### Quick start: standalone mode
 Please, see detailed instructions at [Getting started page](https://github.com/duartej/DV_xAODAnalysis/wiki/Getting-Started).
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
 2. Run the code: __runDVAna__ The executable needs a configuration python file populated with some variables, use the -h option of the executable to see the available variables. Therefore, populate the `analyses` list variable with your favorite analyses, give some input files and run it!
   ```bash
   $ runDVAna configfile.py

   ```   

    
### Quick start: athena-based mode
Please, see detailed instructions at [Getting started page](https://github.com/duartej/DV_xAODAnalysis/wiki/Getting-Started).

1. First time setup. Start from a fresh shell on lxplus:
    ```bash
    $ setupATLAS
    $ cd $TEST_AREA
    # download the package
    $ git clone https://github.com/duartej/DV_xAODAnalysis.git
    # setup the AhtAnalysis package, (you can find last available version on rcsetup -r)
    $ lsetup 'asetup AthAnalysisBase,2.3.36,here'   
    # build the subpackages, for each subpackage SUBPKG in Cuts, Tools, Analyses
    $ cd $SUBPKG/cmt
    $ cmt config && cmt make -j8

    ```
2. Run the code: prepare a `jobOptions.py` and schedule in the top sequence the DV analysis algorithms you want to run and/or associated to the `ToolSvc` the tools/cuts you want to use. Then, use the `athena.py` executable to rund it
   ```bash
   $ athena.py jobOptions.py 2>&1 | tee logout.out

   ```   



## Documentation
 * [Getting started](wiki/Getting-Started): compilation and set-up
 * [Analysis instructions](wiki/Analysis-Instructions): how to do an analysis
 * [Package description](wiki/DV_xAODAnalysis-package-description): Software design