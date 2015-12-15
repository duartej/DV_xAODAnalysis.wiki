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
      datamembers_initialization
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
   You have to instantiate each histogram using the [methods](https://github.com/duartej/DV_xAODAnalysis/blob/master/DVTools/DVTools/PlotsManagerTool.h) of the `PlotManagerTool` inside the `void bookHists(PlotsManagerTool * pm)` mtehod and then you can used the histograms along the analysis as usually
   ```c++
   void bookHists(PlotsManagerTool * pm)
   {
         // the book methods signature of the PlotManagerTool (bookTH1, bookTH2) 
         // mimics exactly the signature of the ROOT histogram classes
         m_enlightingHisto = plotmanager->bookTH1<TH1F>("greatObservable","Title;x title",nBins,xMin,xMax);
         m_anotherCoolHisto = plotmanager->bookTH2<TH2I>("coolObsInt","Title; x-title;y-title",nBinsX,xMin,xMax,nBisnY,yMin,yMax);
   }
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
   5. Initialize the tools in the `MyAna::initialize` method. You can change there some default properties of the cuts/tools if you want. You have to respect the order of instantiation (if there are dependences between tools, these dependencies must be respected)

      ```c++
      bool DV::MyAna::initialize()  
      {
          // configure CutsA: get the concrete cuts using the handle, 
          // you have to include the relevant header then! 
          auto cutsA = dynamic_cast<DV::CutsA*>(&*m_cutsA);
          // Set the property you want to change (similarly as in athena)
          if(cutsA->setProperty("somePropertyToChange",someNewValue).isFailure())
          { 
              return false;
          }
          // extra things to do...

          return true;
      }
      ```
