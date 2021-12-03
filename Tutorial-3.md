With the advancement of additive manufacturing technologies recently, the design of man-made materials comprising of several unit cells are of utmost importance.  The selection of unit cells (depicted below) is crucial further for optimizing the structural response. <br />


<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%203/images/master.PNG" width=600 align=left>  

There are several benefits, in particular, to the design of such unit cells (may have holes of circular, elliptical or square shape) being lightweight in nature. These structures can be used for applications like soft robotics, biomechanics and in the automotive domain particular to crash applications.       <br />

In this study, we have randomly assembled the predefined unit cells for simple static analysis. The choice of the unit cell is dependent on the application. We apply compression on the right side and the left side is fully constrained. The deformation is plotted at the last time step. After observing carefully, we notice the centerline deflection follows the trigonometric kind of function here 

<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%203/images/img1.PNG" width=400 align=left>  

After rearranging the cells under the same boundary condition qualitatively we get the same response however the sign of the curve is changed
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%203/images/img2.PNG" width=400 align=left> <br />
However, in the third case, we see compressive is dominant over the bending and results in a compressed state. 

<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%203/images/img3.png" width=400 align=left> <br />
The beauty of this analysis lies in the tunable response based on the rearrangements of unit cells. And such features can be used for developing smart structures e.g. if we want to have flapping mode 2 or compression mode such concepts can be applied. The design of the structure can club with data science & ML-based algorithms for selecting the best combination of unit cells for the target design. The subject is just not limited to structural applications but can also be explored for vibroacoustic phenomena. 
 