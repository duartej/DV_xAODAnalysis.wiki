# <img src="https://cloud.githubusercontent.com/assets/1272673/11740789/9315c210-9ffd-11e5-8cec-cc1ddd66f2e4.png" width="64">  DV_xADOAnalysis: Analysis framework for Run 2 DV analysis  

Dual-use framework intended for the multi-track and dilepton displaced-vertices analyses in ATLAS. The framework is able to read xAOD files, in particular samples created after a large-d0 enhanced re-tracking and a posterior vertex reconstruction (using [RPVDispVrt](https://svnweb.cern.ch/trac/atlasoff/browser/Reconstruction/VKalVrt/RPVDispVrt) athena-package). The framework can be used both in an athena-based mode (__AthAnalysisBase__) or in standalone (__RootCore__/__EventLoop__).

The main use-case of this framework is to run one or several `analysis` algorithms, each of them have their own histograms and do their own event loop. The framework provides also a common set of tools, cuts (and utils presumably) to be used in the analyses and which harmonize them. 

If you want to implement your own analysis, take a look at the existing `analysis` (in __DVAnalyses__ sub-package) and try to modify a similar one to your necessities. An analysis must inherit from the `AlgBase` and you have to include some extra modifications (see [how-to implement an analysis](Analysis-Extend)). An analysis should be created either on standalone or in athena-mode (there is no need to introduce extra complications to your code), although there is nothing prevent you to create it as dual-use 

This package is composed by several sub-packages which can be used independently:
 * __DVCuts__: classes used to filter events or some particular objects in the events 
 * __DVTools__: utilities classes which are used by the algorithms to help them in performing some tasks
 * __DVAnalyses__: algorithms used to perform an analysis. An analysis takes some data, uses some cuts to filter the data, performs some manipulations (sometimes with the help of some tools), and obtain results (histograms, tables, cutflows, ...)
 * __DVEventLoopCore__: the core classes and the main executable __runDVAna__ to build the __RootCore__/__EventLoop__ specific framework

### Quick start: standalone mode
 Please, see detailed instructions at [Getting started page (standalone)](https://github.com/duartej/DV_xAODAnalysis/wiki/Getting-Started#standalone-mode-rootcoreeventloop).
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
 2. Run the code: __runDVAna__ The executable needs a configuration python file populated with some variables, use the -h option of the executable to see the available variables. Therefore, populate the `analyses` list variable with your favorite analyses, give some input files and run it!
   ```bash
   $ runDVAna configfile.py

   ```
 __If you get some error related with the inability to find the `configfile.py` file, please report it to me (jorge.duarte.campderros< >cern.ch). Meanwhile, a workaround is provided, assuming your `configfile.py` is located in $RUNFOLDER path:__
   ```bash
   # in a bash terminal (please, look elsewhere for the equivalence on a different terminal flavor)
   export PYTHONPATH=$PYTHONPATH:$RUNFOLDER
   ```

    
### Quick start: athena-based mode
Please, see detailed instructions at [Getting started page (athena)](https://github.com/duartej/DV_xAODAnalysis/wiki/Getting-Started#athena-mode-athanalysisbase).

1. First time setup. Start from a fresh shell on lxplus:
    ```bash
    $ setupATLAS
    $ cd $TEST_AREA
    # download the package
    $ git clone https://github.com/duartej/DV_xAODAnalysis.git
    # setup the AhtAnalysis package, (you can find last available version on rcsetup -r)
    $ lsetup 'asetup AthAnalysisBase,2.3.36,here'   
    # build the subpackages, for each subpackage SUBPKG in DVTools, DVCuts, DVAnalyses, DVUtils
    # It is important to respect that compilation order!!
    $ cd $SUBPKG/cmt
    $ cmt config && cmt make -j8

    ```
2. Run the code: prepare a `jobOptions.py` and schedule in the top sequence the DV analysis algorithms you want to run and/or associated to the `ToolSvc` the tools/cuts you want to use. Then, use the `athena.py` executable to rund it
   ```bash
   $ athena.py jobOptions.py 2>&1 | tee logout.out

   ```   



## Documentation
 * [Getting started](wiki/Getting-Started): compilation and set-up
 * [Hot-to extend the package](wiki/Analysis-Extend): creating new algorithms or dual-use cuts and tools 
 * [Package description](wiki/DV_xAODAnalysis-package-description): Software design