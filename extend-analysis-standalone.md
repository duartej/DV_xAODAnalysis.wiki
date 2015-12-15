### Creating an analysis
In this example,
 * the name of the analysis class is __MyAna__
 * the cuts that the analysis uses are: __CutsA__, __OtherCutsB__
 * the tools that the analysis use directly are: __ASuperTool__
 * the tools that the analysis use indirectly , __AToolUsedByACut__ is used by __OtherCutsB__

#### Standalone mode
1. Create the header, under the [Analyses/Analyses](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/DVAnalyses) folder and the implementation file under the [Analyses/Root](https://github.com/duartej/DV_xAODAnalysis/tree/master/DVAnalyses/Root) folder

2. Inherit your analysis from the virtual class `AlgBase`. Optionally, but highly recommended, include it in the namespace `DV`
   ```c++
   ...
   #include "Analyses/AlgBase.h"

   namespace DV 
   {
       class MyAlg : public AlgBase 
       {
          ...
   ```
   Note that you must implement the pure virtual functions declared at the `AlgBase` base class
    * `void bookHists(PlotsManagerTool * pm)` : instantiation of the histograms
    * `bool initialize()`: initialization of the tools (and other stuff if you need)
    * `bool execute(xAOD::TEvent*)`: actual job per event
    * `bool finalize()`: finalize the tools
    * `void assignCutsAndTools()`: booking the name of the tools (in a very strict format *ToolType/ToolName*), used directly or indirectly by the analysis
   
   And also the constructor implementation must contain a mandatory call to the assignCutsAndTools() method
   ```c++
    DV::MyAna::MyAna() :
      datamembersblabla(),
      ...
      m_enlightingHisto(nullptr),
      m_anotherCoolHisto(nullptr),
      m_cutsA("DV::ICutsA/CutsA"),
      m_otherCutsB("DV::IOtherCutsB/OtherCutsB").
      m_asuperTool("DV::IASuperTool/ASuperTool")      
    { 
       // some other stuff if you need ...
       // Mandatory: declare the necessary cuts this method needs
       assignCutsAndTools();
    }
    ```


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
   You have to instantiate each histogram using the [methods](https://github.com/duartej/DV_xAODAnalysis/blob/master/DVTools/DVTools/PlotsManagerTool.h) of the `PlotManagerTool` inside the `void bookHists(PlotsManagerTool * pm)` and then you can used them as usually
   ```c++
   void bookHists(PlotsManagerTool * pm)
   {
         // the book methods signature of the PlotManagerTool (bookTH1, bookTH2) 
         // mimics exactly the signature of the ROOT histogram classes
         m_enlightingHisto = plotmanager->bookTH1<TH1F>("greatObservable","Title;x title",nBins,xMin,xMax);
         m_anotherCoolHisto = plotmanager->bookTH2<TH2I>("coolObsInt","Title; x-title;y-title",nBinsX,xMin,xMax,nBisnY,yMin,yMax);
   }

         
4. Define a tool handle for each cut and tool you use directly as private members.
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

5. Implement the pure virtual functions from AlgBase: 

