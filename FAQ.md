### **“Error evaluating ‘StopFcn’ callback of SubSystem block (mask) ‘dirdyna_walkman_robotran/To MBS anim file’. Undefined function or variable ‘model_name’.”**

Before starting the Simulink simulation you have to run the script **init.m**. otherwise you can fix the error writing 

`model_name= 'dirdyna_walkman_robotran'`

in the command window.



### **How to visualize the 3D animation with robotran.**

Open the file **walkman_robotran/dataR/walkman_robotran.mbs** with Robotran. Then click on “Animate 3D model” and open the file **walkman_robotran/animationR/simdir.anim**.