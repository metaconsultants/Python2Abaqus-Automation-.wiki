<p> Tyres are available in different segments in automotive markets e.g Truck, car, 2 wheeler etc. Tyre is important because it carries the complete weight of the sprung & unsprung mass. From the manufacturing point of view, it is a complexly engineered component and involves several complex processes (vulcanization). This is due to different material assignments across the section. From a mechanics point of view, one can imagine the cut section of the tyre as a cord-rubber composite (as shown here).

<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%202/images/Img1.PNG" width=200 align=left>
The shear strength, the position of the cord its spacing plays an important role in determining the life of tyre. When the steering angle is given as an input, different forces generate at the tyre road contact interface. 


<p>Under the application of wind pressure loading, modelling of <code>C type</code> & <code>I type</code> of stud is illustrated. Using python interface, the model was built and under-pinned boundary conditions at top and bottom end static analysis was performed. The section of studs was modelled using shell element with 0.5 mm thickness and the material property was assigned as 170 GPa. The discretization follows  quad type of <code>S4</code> elements. Since we are expecting a significant amount of bending, it is recommended to use large deformation analysis <code>NLGEOM = On</code>. For the same pressure, the magnitude of deformation (U) plotted at the last time step for C and I stud. Since there is no return length for I stud, we can also observe a kind of wrinkling at the top and bottom ends. </p>
<img src="https://github.com/metaconsultants/Python2Abaqus-Automation-/blob/main/Tutorial%202/images/Img2.PNG" width=300 align=left>
<p>It is to be noted that the magnitude of deformation for I stud is more  <br />
in comparison to C stud.</p>
