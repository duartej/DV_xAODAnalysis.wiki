## How to extend the package
In order to make your code legible and understandable by others than you (and probably than the *today-you*), follow coherently the same [coding style](framework-coding-style-rules) than the rest of the framework.

### Creating a new analysis 
Before implementing your own analysis, you have to decide whether you want a standalone or athena-based analysis. In principle you can implement a dual-use analysis but there is no gain by doing it so. Therefore, we highly recommend to choose one of the two approaches (and probably we are not going to support dual-use analysis).

After you make the decision, you should take a look at the existing analysis in the [Analyses sub-package](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses) (`Root` folder for standalone, `src` folder for athena-based) and try to modify a similar one to your necessities (eventually a utility script will be available to create an skeleton analysis from scratch). 

Follow the links to get instructions for each mode

* [__Standalone mode__](extend-analysis-standalone)
* [__AthAnalysis mode__](extend-analysis-athena)

###  Creating a new dual-use tool/cuts
The package contains a set of tools and cuts which are planned to be progressively extended as needed. Check before you decide to implement a tool or cut, whether it already exists any similar to what you need, and maybe it is just a matter of extending this tool/cut by implementing some new methods. If not, and you think is absolutely necessary to implement a new one, you must follow strictly the implementation rules described in the following link. 

* [__Dual-use tool/cut implementation__](extend-tools-standalone)