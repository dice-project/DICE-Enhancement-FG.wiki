Check out DICE-FG and get into the main directory:
```
svn co https://github.com/dice-project/DICE-Enhancement-FG
cd DICE-Enhancement-FG/trunk/
```
The following command runs a demo of the estimation algorithms:
```
./bin/run_dicefg.sh MCR_FOLDER ./regression/test1/configuration_test_est.xml
```
where MCR_FOLDER needs to be replaced with the installation folder of the MCR. See _bin\readme.txt_ for additional information.

Similarly, the following command runs a demo of the fitting routines:
```
./bin/run_dicefg.sh MCR_FOLDER ./regression/test1/configuration_test_fit.xml
```
