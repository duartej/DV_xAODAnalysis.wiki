## How to extend the package
In order to make your code legible and understandable by others than you (and probably than the *today-you*), follow coherently the same [coding style](framework-coding-style-rules) than the rest of the framework.

### Creating a new analysis 
Before implementing your own analysis, you have to decide is whether you want a standalone or athena-based analysis. In principle you can implement a dual-use analysis but there is no gain by doing it so. Therefore, we highly recommend to choose one of the two approaches (and probably we are not going to support dual-use analysis).

After you make the decision, you should take a look at the existing analysis in the [Analyses sub-package](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses) (`Root` folder for standalone, `src` folder for athena-based) and try to modify a similar one to your necessities (eventually a utility script will be available to create an skeleton analysis from scratch). 

Let's exemplify the analysis creation by assuming
 * the name of the analysis class is __MyAna__
 * the cuts that the analysis uses are: __CutsA__, __OtherCutsB__
 * the tools that the analysis use directly are: __ASuperTool__
 * the tools that the analysis use indirectly , __AToolUsedByACut__ is used by __OtherCutsB__

Follow the links to get instructions for each mode

##### [Standalone mode](extend-analysis-standalone)
##### [AthAnalysis mode](extend-analysis-athena)

###  Creating a new tool
