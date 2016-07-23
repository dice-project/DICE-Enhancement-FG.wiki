# Enhancement Tools: FG Module (DICE-FG)

## Introduction
The Filling-the-Gap (FG) module of the DICE Enhancement Tool is designed to achieve the following objectives:
* Provide statistical estimation algorithms to infer resource consumption of an application.
* Provide fitting algorithms to match monitoring data to parametric statistics distributions.
* Use the above algorithms to parameterize UML models annotated with the DICE profile.
* Acquire data via JSON and the DICE monitoring platforms (DMON).
* Provide support for parallel estimation, in order to reduce the computational cost of inference.

A high-level overview of the tool architecture is given in the figure below:

![](https://github.com/dice-project/DICE-Enhancement-FG/blob/master/doc/dice-fg-arch.png)

The logical components of the DICE-FG tool are the **Analyzer** and the **Actuator**:
* **DICE-FG Analyzer**: The DICE-FG Analyzer executes the statistical methods necessary to obtain the estimates of the performance models parameters, relying on the monitoring information available on the input files. 
* **DICE-FG Actuator**: The DICE-FG Actuator updates in the UML model the parameters of the models, e.g., resource demands, think times, etc., which are obtained from the DICE-FG Analyzer.

## Prerequisites
* Ubuntu 12.04 or later.
* [[Matlab Compiler Runtime|http://www.mathworks.com/products/compiler/mcr/]] (MCR), version 7.17 (R2012a). This is a royalty-free runtime that does _not_ require owning a Matlab license. 

## Getting started
First of all let's checkout DICE-FG and get into the main directory:
```
svn co https://github.com/dice-project/DICE-Enhancement-FG
cd DICE-Enhancement-FG/trunk/
```
We can launch a demo of the estimation routines using
```
./bin/run_dicefg.sh <MCR_FOLDER> ./regression/test1/configuration_test_est.xml
```
where <MCR_FOLDER> needs to be replaced with the installation folder of the MCR; more details can be found in the _readme.txt_ file under the _bin\_ folder.

Similarly, a demo for the fitting routines is run using
```
./bin/run_dicefg.sh <MCR_FOLDER> ./regression/test1/configuration_test_fit.xml
```
## Estimation algorithms

* Complete Information (**est-ci**): Estimation of mean execution times (service demand) based on the method proposed in "Juan F. Pérez, Giuliano Casale, Sergio Pacheco-Sanchez: Estimating Computational Requirements in Multi-Threaded Applications. IEEE Trans. Software Eng. 41(3): 264-278 (2015)"

* Utilization-based regression (**est_ubr**):  Estimation of mean execution times (service demand) based on utilization-based linear regression of average throughput against resource utilization.

## Defining a new analysis
DICE-FG analyses are entirely specified using a **XML configuration file** provided in input to run_dicefg.sh script. The general structure of the configuration file is as follows
```
<?xml version="1.0" encoding="utf-8"?>
<DICE-FG>   
    <verbose>...</verbose>
    <metric>
        <method>...</method>
        <parameter name='...' value='...' />
    </metric>
    ...
    <metric>
        ...
    </metric>
</DICE-FG>
```
where '...' need to be replaced by concrete values. A list of parameters and their permitted values can be found in the [[Configuration XML Manual | https://github.com/dice-project/DICE-Enhancement-FG/blob/master/doc/DICE-FG-Configuration-XML.pdf]].

Once the XML configuration file is created, the *run_dicefg.sh* script can be run as shown in the previous section to carry out the FG analysis. For example, if the configuration is stored in *config.xml* we can simply type
```
./bin/run_dicefg.sh <MCR_FOLDER> config.xml
```

## Creating an input data file

Input data files are specified either using JSON files (.json extension) or MATLAB's files (.mat extension). Two kind of datasets can be provided in input to FG:
* **Resource dataset**: measurements associated to a given resource, e.g., utilization at VM 1. 
* **Graph dataset**: measurements arising to a network of connected resources, e.g., end-to-end latency in distributed application.

The easiest way to specify each dataset is a MATLAB cell array. However, users without a MATLAB license can either use [[GNU octave | https://www.gnu.org/software/octave/]] or specify the dataset using JSON. A detailed description of the requires data structure is provided in the [[Input Data Manual | https://github.com/dice-project/DICE-Enhancement-FG/blob/master/doc/DICE-FG-Input-Data.pdf]].

## Contact
*Maintainer*: Giuliano Casale, Imperial College London: g.casale _AT_ imperial.ac.uk
