### Creating an analysis: AthAnalysis mode
In this example,
 * the name of the analysis class is __MyAna__
 * the cuts that the analysis uses are: __CutsA__, __OtherCutsB__
 * the tools that the analysis use directly are: __ASuperTool__
 * the tools that the analysis use indirectly , __AToolUsedByACut__ is used by __OtherCutsB__

**Note that most of the steps described here can be obtained from a regular AthAnalysis turorial or reference** (see for instance [here](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AthAnalysisBase)).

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

3. If you want to incorporate some histograms, define them as private members of your class
   ```c++
   // before namespace DV and the class declaration
   // forward declaration
   class TH1F;
   class TH2I;
   ...
   // class declaration, public members, etc...
          private: 
             ... 
             TH1F * m_enlightingHisto;
             TH2I * m_anotherCoolHisto;
             ...
   ```
   You can use the `THistSvc` service to handle the histograms and file (see later). Instantiate the histograms and register them to the service in the `initialize` method,
   ```c++
    StatusCode DV::TrkBasicPlots::initialize()
    {
        // Histograming... create service handle, not need to be a datamember
        ServiceHandle<ITHistSvc> histSvc("THistSvc",name()); 
        CHECK( histSvc.retrieve() );
    
        // Creating histos
        m_enlightingHisto = new TH1I(blablahconstructorargs); 
        // Registering histo, notice the 1st argument format /STREAMNAME/HISTONAME
        // STREAMNAME should be the same than in the jobOptions (see later)
        CHECK( histSvc->regHist("/MyAna/enligthingHisto",m_enlightingHisto) );
        // do the same for all the histos you have
   ```
4. **Tools** and **Cuts**.
   1. Define a tool handle for each cut and tool you use directly as private members.
     ```c++
     // previous stuff and includes
     ...
     // Tool handle and cuts, tools includes
     #include "AsgTools/ToolHandle.h"

     #include"Cuts/ICutsA.h"
     #include"Cuts/IOtherCutsB.h"
     #include"Tools/IASuperTool.h"
   
     // class declaration, public members, etc...
            private: 
               ... 
               // cuts
               ToolHandle<DV::ICutsA> m_cutsA;
               ToolHandle<DV::IOtherCutsB> m_otherCutsB;
               // tools
               ToolHandle<DV::ISuperTool> m_superTool;
               ...
     ```
   2. Initialize each tool/cut in the constructor member initialization list, using the strict name: *ToolType/ToolName* being 
      * *ToolType*: the tool/cut interface class name, including the namespace (if any, most probably `DV`)
      * *ToolName*: the tool/cut class name
      ```c++
      DV::MyAna::MyAna() :
         otherdatamembers,
         ...
         m_cutsA("DV::ICutsA/CutsA"),
         m_othercutsB("DV::IOtherCutsB/OtherCutsB"),
         m_superTool("DV::IASuperTool/ASuperTool"),
      { 
         ...
      ```
   3. Book all the tools and cuts, including the indirectly used, in the `MyAna::assignCutsAndTools` method, to let the framework know which tools should be loaded. Note that in that case the *ToolType* is referring to the base class (not the interface)
      ```c++
      void DV::MyAna::assignCutsAndTools()  
      {
           // directly used by the analysis
           m_toolnames.push_back("DV::CutsA/CutsA");
           m_toolnames.push_back("DV::OtherCutsB/OtherCutsB");
           m_toolnames.push_back("DV::ASuperTool/ASuperTool");
           // inderectly used by the OtherCutsB class
           m_toolnames.push_bask("DV::AToolUsedByACut/AToolUsedByACut"):
      }
      ```

   4. Initialize the tools in the `MyAna::initialize` method. You can change there some default properties of the cuts/tools if you want. You have to respect the order of instantiation (if there are dependences between tools, these dependencies must be respected). You can retrieve them here as well (using the retrieve method) and checking that the tool was actually loaded

      ```c++
      bool DV::MyAna::initialize()  
      {
          // Example of configuring a tool
          // configure CutsA: get the concrete cuts using the handle, 
          // you have to include the relevant header then! 
          auto cutsA = dynamic_cast<DV::CutsA*>(&*m_cutsA);
          // Set the property you want to change (similarly as in athena)
          if(cutsA->setProperty("somePropertyToChange",someNewValue).isFailure())
          { 
              return false;
          }
          
          // Example retrieving the tool, just to check it -- JDC FIXME: check that syntax 
          CHECK( m_otherCutsB.retrieve() );

          return true;

      }
      ```
        
    


As the analysis derives also from the `AthAnalysisAlgorithm` the mechanisms to configure the analysis in the jobOptions are available as well. The tools and cuts should be used as in athena, through the `ToolHandle` service and treat them as in athena: retrieve and initialize tools/cuts in the `initialize` method of the analysis, use the evtStore data-member to access to the event data, ...
```
// Example implementation of the initialize: tool/cuts retrieving, initialization, ...
StatusCode DV::MyAna::initialize()
{
    // retrieve an init tools/cuts (configured via jobOptions)
    CHECK( m_cutsB.retrieve() );   // note m_cutsB is a private datamember declared  in the header
                                   // as ToolHandle<DV::Cuts
    
```

