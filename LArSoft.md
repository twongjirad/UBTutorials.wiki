# Ramblings on LArSoft

## The code in an inaccurate nutshell

LArSoft is a collection repositories that provide data type definitions, simulation, and reconstruction tools for the LArTPC community at Fermilab.

There are four repositories:

* LArData: defines data types that aim to be experiment agnostic
* LArSim: code that performs simulation
* LArReco: reconstruction algorithms
* LArAna: analysis tools

LArSoft is built on two other packages

* ART: this defines the data storage format.  It also defines the program structure.
* NuTools: this defines the interface to Geant4

## Survival Guide

LArSoft is a complicated beast. To make things more interesting, it also changes rapidly.  A solution might have a lifetime of a month before changes require one to update a program.  The key to working wit LArSoft is to make peace with the chaos.

The intention of LArSoft is to provide a framework where a given user will typically do two things:

* use existing data products to make another data product. for example, in reconstruction, you might think of a new hit finder which takes in waveform data products and makes hit objects.  you read from the art file and store your stuff back into the art file. 
* use existing data products and dump out an analysis product like a ntuple of variables or a histogram

Both tasks are accomplished by creating a concrete daughter class of an abstract ART class.  Such classes are known as art modules. For the first task of making products one defines a new class inheriting from art::EDAnalyzer.  To dump out analysis variables, make an art:EDProducer. 

Finally, all these analyzer and producer modules need parameters to operate properly.  We provide such parameters through a configuration file format known as a 'fcl' file.  In practice, you will use a whole list of producers and analyzers written by others.  You'll configure those pieces of code using some set of default or "official" fcl files.

In principle, to do something useful, one:

* spins up a build environment
* makes a new working folder
* write a concrete EDAnalyzer or EDProducer
* if your EDProducer makes a new data type that needs to go into the art file, you have to provide art with its definition through some special classdef.xml file
* define a simple build instruction file, called a CMake file, that allows the build environment to compile your code and it in the right locations for the LArSoft executable, lar, to use it
* grab/locate the default fcl files for the upstream modules you'll depend on.  then write your own fcl to control your module. finally put it all together by writing up a driver fcl file


Despite the best efforts of the designers', in the end, the use of the framework isn't very easy. (Probably doesn't seem so anyway.) This is probably in large part due to the fact that because everything is so new, documentation is not really existent. You'll have to do a lot of digging around in source code to understand what is going on with any particular module. This makes being able to read C++ a key skill.

Also, the ART output file that all the data products are stored can't be opened up and used very readily. You have to make an analyzer and dump it out into some other format for easier manipulation.  The above would probably be fine if wasn't for the fact that, for reasons unknown to me, the time to build LArSoft code is quite slow, making development trying on ones patience and ability to focus. (I have a trick that can help reduce this build time.)

LArLite is an attempt to solve one of these problems, really the latter. The build environment is simpler, only being dependent on ROOT.  It also provides python bindings so that one can code up in python and threfore allowing for an environment for more rapid prototyping. (But any final algorithm that can process a decent amount of data will still be in C++.) The drawback is that one needs an added data conversion step from LArSoft to LArLite files.  Also, making a new data product in LArSoft and bringing it into LArLite, while not complicated, requires some voodoo (hint: something to do with the lite-scanner LArSoft module).