### Creating an analysis: AthAnalysis mode
In this example,
 * the name of the analysis class is __MyAna__
 * the cuts that the analysis uses are: __CutsA__, __OtherCutsB__
 * the tools that the analysis use directly are: __ASuperTool__
 * the tools that the analysis use indirectly , __AToolUsedByACut__ is used by __OtherCutsB__

1. Create the header, under the [Analyses/Analyses](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/DVAnalyses) folder and the implementation file under the [Analyses/src](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/Root) folder

2. Inherit your analysis from the virtual class `AlgBase`, which it inherits from `AthAnalysisAlgorithm`. Optionally, but highly recommended, include it in the namespace `DV`
   ```c++
   ...
   #include "Analyses/AlgBase.h"

   namespace DV 
   {
       class MyAlg : public AlgBase 
       {
          ...
   ```
   Note that you must implement the pure virtual functions declared at the `AthAnalysisAlgorithm` base class
    * `StatusCode initialize()`: initialization of the tools, histograms and other stuff if you need
    * `StatusCode execute()`: actual job per event
    * `StatusCode finalize()`: finalize the tools

