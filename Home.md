# Analysis framework for Run 2 DV analysis

Dual-use framework intended for the multi-track and dilepton displaced-vertices analyses in ATLAS. The framework is able to read xAOD files, in particular samples created after a large-d0 enhanced re-tracking and a posterior vertex reconstruction (using **RPVDispVrt** athena-package). The framework can be used both in an athena-based mode (AthAnalysis) or in standalone (__RootCore__/__EventLoop__).

This package is composed by several sub-packages which can be used independently:
 * __Cuts__: classes used to filter events or some particular objects in the events 
 * __Tools__: utilities classes which are used by the algorithms to help them in performing some tasks
 * __Analyses__: algorithms used to perform an analysis. An analysis takes some data, uses some cuts to filter the data, performs some manipulations (sometimes with the help of some tools), and obtain results (histograms, tables, cutflows, ...)
 * __DVEventLoopCore__: the core classes and the main executable __runDVAna__ to build the __RootCore__/__EventLoop__ specific framework

### Quick start: standalone mode

### Quick start: athena-based mode

## Documentation
 * [Getting started](wiki/Getting-Started): compilation and set-up
 * [Analysis instructions](wiki/Analysis-Instructions): how to do an analysis
 * [Package description](wiki/DV_xAODAnalysis-package-description): Software design
