Let's design a spring using automation in Abaqus which considers the following parameters
* Outer diameter (De)
* Inner diameter (Di)
* Thickness (t)
* Cone height of an unloaded disc spring (h0)
* Height of an unloaded disc spring (l0)

<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%204/discspring1.png" width=400 align=left>  
The idea is to compute spring load vs travel curve using a simple axis-symmetric model. There are several benefits in particular to axis-symmetric calculations, first of all, it's very quick one can generate or derive a very large set of simulation decks. An axis-symmetric model was compressed by using a rigid body that is in contact (node 2 surface interaction) with spring at the lower and upper sides.  We assumed a frictional contact between rigid body and spring. The coefficient of friction was assumed as 0.1.  The amount of compression and material selection depends on the user. As of now, the material used here is purely elastic in nature, but from a Practical point of view, elastoplastic material would be an ideal case for such application.  The deformed state is shown below at the last step. 

<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%204/u_undeformed.png" width=350 align=left>   
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%204/u_deformed.png" width=350 align=left> 
  
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%204/stress.png" width=350 align=left>   
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%204/stress2.png" width=350 align=left> 

 in particular, to the design of such unit cells (may have holes of circular, elliptical or square shape) being lightweight in nature. These structures can be used for applications like soft robotics, biomechanics and in the automotive domain particular to crash applications.       <br />

In this study, we have randomly assembled the predefined unit cells for simple static analysis. The choice of the unit cell is dependent on the application. We apply compression on the right side and the left side is fully constrained. The deformation is plotted at the last time step. After observing carefully, we notice the centerline deflection follows the trigonometric kind of function here 