# DICE Enhancement Tools - FG Module

## Introduction
The Filling-the-Gap (FG) module of the DICE Enhancement Tool is designed to achieve the following objectives:
* Provide statistical estimation algorithms to infer resource consumption of an application.
* Provide fitting algorithms to match monitoring data to parametric statistics distributions.
* Use the above algorithms to parameterize UML models annotated with the DICE profile.
* Acquire data via JSON and the DICE monitoring platforms (DMON).
* Provide support for parallel estimation, in order to reduce the computational cost of inference.

The logical components of the DICE-FG tool are the **Analyzer** and the **Actuator**:
* **DICE-FG Analyzer**: The DICE-FG Analyzer executes the statistical methods necessary to obtain the estimates of the performance models parameters, relying on the monitoring information available on the input files. 
* **DICE-FG Actuator**: The DICE-FG Actuator updates in the UML model the parameters of the models, e.g., resource demands, think times, etc., which are obtained from the DICE-FG Analyzer.

## Pre-requisites

The FG module requires the Matlab Compiler Runtime (MCR), a royalty-free runtime that does _not_ require owning a Matlab license. Detailed instructions on installation and MCR version to use are provided under the [[bin\readme.txt|bin\readme.txt]] file.  