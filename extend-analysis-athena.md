### Creating an analysis: AthAnalysis mode
In this example,
 * the name of the analysis class is __MyAna__
 * the cuts that the analysis uses are: __CutsA__, __OtherCutsB__
 * the tools that the analysis use directly are: __ASuperTool__
 * the tools that the analysis use indirectly , __AToolUsedByACut__ is used by __OtherCutsB__

1. Create the header, under the [Analyses/Analyses](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/DVAnalyses) folder and the implementation file under the [Analyses/src](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/Root) folder

2. Inherit your analysis from the virtual class `AlgBase`, which inherits from `AthAnalysisAlgorithm`. Optionally, but highly recommended, include it in the namespace `DV`
   ```c++
   ...
   #include "Analyses/AlgBase.h"

   namespace DV 
   {
       class MyAlg : public AlgBase 
       {
          // Constructor as in athena (inherit from AthAnalysisAlgorithm
          MyAlg(const std::string & name, ISvcLocator * pSvcLocator); 
          ...
   ```
   Note that you must implement the pure virtual functions declared at the `AthAnalysisAlgorithm` base class
    * `StatusCode initialize()`: initialization of the tools, histograms and other stuff if you need
    * `StatusCode execute()`: actual job per event
    * `StatusCode finalize()`: finalize the tools

As the analysis derives also from the `AthAnalysisAlgorithm` the mechanisms to configure the analysis in the jobOptions are available as well. The tools and cuts should be used as in athena, through the `ToolHandle` service and treat them as in athena: retrieve and initialize tools/cuts in the `initialize` method of the analysis, use the evtStore data-member to access to the event data, ...
```
// Example implementation of the initialize: tool/cuts retrieving, initialization, ...
StatusCode DV::MyAna::initialize()
{
    // retrieve an init tools/cuts (configured via jobOptions)
    CHECK( m_cutsB.retrieve() );   // note m_cutsB is a private datamember declared  in the header
                                   // as ToolHandle<DV::Cuts
    
```

