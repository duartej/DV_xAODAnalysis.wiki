## Code Implementation
The idea behind the code is that there are several 
analysis "algorithms", each of which have their own 
histograms and do their own event loop,
and one or more of them can be run at a time, controlled by 
adding (or not adding) them to the vector m_analysisAlgs
in DVEventLoop.cxx::addAnalysisAlgs().
if you want to make changes, take a look at the existing "algs" 
and see if you can just add some histograms to one of them, or, 
write a new module inheriting from DVBase - just need to 
remember to also add it to LinkDef.h