## How to extend the package

### Creating a new analysis 
Before implementing your own analysis, you have to decide is whether you want a standalone or athena-based analysis. In principle you can implement a dual-use analysis but there is no gain by doing it so. Therefore, we highly recommend to choose one of the two approaches (and probably we are not going to support dual-use analysis).

After you make the decision, you should take a look at the existing analysis in the [Analyses sub-package](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses) (`Root` folder for standalone, `src` folder for athena-based) and try to modify a similar one to your necessities (eventually a utility script will be available to create an skeleton analysis from scratch). 

Let's exemplify the analysis creation by assuming
 * the name of the analysis class is __MyAna__
 * the cuts that the analysis uses are: __CutsA__, __OtherCutsB__
 * the tools that the analysis uses are: __ASuperTool__, __AVeryUsefulTool__, __AnAlmostDoEverythingTool__

#### Standalone mode
 1. Create the header, under the [Analyses/Analyses](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/DVAnalyses) folder and the implementation file under the [Analyses/Root](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/Root) folder
 2. Inherit your analysis from the virtual class `AlgBase`. 
    1. If you want to incorporate some histograms, define them as private members of your class. 
    2. Define a tool handle for each cut and tool you use as private members.
    3. Implement the pure virtual functions from AlgBase: 
       * `void bookHists(PlotsManagerTool * pm)` 
       * `bool initialize()`
       * `bool execute(xAOD::TEvent*)`
       * `bool finalize()`
       * `void assignCutsAndTools()`



An analysis must inherit from the AlgBase and you have to include some extra modifications (see how-to implement an analysis). An analysis should be created either on standalone or in athena-mode (there is no need to introduce extra complications to your code), although there is nothing prevent you to create it as dual-use