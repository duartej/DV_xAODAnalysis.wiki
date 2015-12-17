## Code Implementation
The version control code is defined by a major (XX) and minor (XX) numbers preceded by v: *vXX.YY*. A change is those numbers represent:
 * *YY+1*: Minor improvements or features, bug fixes; keeping the full compatibility with all the YY minor version with the same major number XX
 * *XX+1*: Major changes, improvements or features, can break compatibility with previous XX numbers; some level of maturity reached

__CAREFUL PARTIALLY OBSOLETE__

The idea behind the code is that there are several 
analysis "algorithms", each of which have their own 
histograms and do their own event loop, which uses several
tools and a set of cuts, and one or more of them can be run at 
a time.

The algorithms to be run are controlled trough the inclusion (or not)
of the algorithm in the configuration file (a python module).

If you want to develop your own algorithm, take a look at the existing "algs" 
and see if you can just add some histograms to one of them, or, 
write a new module inheriting from `DVAlgBase`, afterwards in order to be known
by the framework you should extend the `DVAlgBuilder` class with the new algorithm
(a new else-if case).

### Overview
#### DVEventLoop: the steering class
The ``DVEventLoop`` class links this framework with the ``RootCore`` package, by inheriting 
from the ``EL::Algorithm``. This class is the entry point to access to the data, via ``xAOD::TEvent`` class
and to perform the event-by-event loop, using the ``DVEventLoop::execute`` method. Therefore, this class is conceptually the equivalent to an "analysis". Each analysis:
* **uses** some ``data``  (`xAOD::TEvent`)
* **has** a set of ``cuts`` to be applied to the ``data`` (inherited from the `DV::CutsBase` class)
* **has** some ``algorithms`` to manipulate the ``data`` (inherited from the `DV::AlgBase` class)
* and **produce** some ``results`` (plots, tables, ...)
Those relations are defining the structure, method and components of the  ``DVEventLoop`` class, as well as the identification of each one of the components  

#### DVAlgBase: the generic algorithm class
The ``DVAlgBase`` class describes any generic algorithm which could be attached to the ``DVEventLoop`` and performs some processes and/or operations using the available data each event. 

#### DVCutsBase: the analysis cuts

#### DVCutsComposite: an aggregation of cuts which is also and "algorithm"

#### PyParser: the parser for configuration

### Class overview
![Class overview](https://cloud.githubusercontent.com/assets/1272673/10939749/96c5c1f2-830c-11e5-9d0a-d6dacf9039d9.png)

