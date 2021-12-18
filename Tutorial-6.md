In this work, we have detailed the python script for computing the maximum stress or strain (equivalent-based / component). As an example, we have considered a dogbone specimen and the dimensions are detailed in the below figure. 

<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%206/dogbone_fig.png" width=600 align=left> 
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%206/dogbone_table.png" width=600 align=left> 

The first step in the scripting is to read the odb file from a  folder.  Then to extract the variables from odb in different step times, which needs to be stored in stepTimes. The next important variables are instance name and element set from which maximum field needs to be extracted. it is also possible to extract the element id on which field variable is maximum.
The script can be further extended to compute the homogenized stress-strain response, vector/scalar product between fibres, orientation change during loading - unloading etc. 
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%206/stress_strain.PNG" width=400 align=left> 
 