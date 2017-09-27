### Description of Input/Output of the Walk-Man Simulink block

*    torque reference(Qq_ref rad): torque reference.
*    position reference(q_ref Nm).
        with your help, we can probably improved these joint controllers
*    control mode selection (servo_type: 0=pos control, 1=torque control).
  *  Motor torque & link torque(Qq_link Nm): in our model motor torque is the same as the link torque
    motor joint pos/vel (q_mot, qd_mot rad, rad/s)
    link joint pos/vel (q_link, qd_link rad, rad/s)
  *  IMU (IMU_waist 15x1 vector): the first 3 data = angular rate (omega rad/s), the next 3 data is the angular acceleration (omega dot rad/s) all expressed in a xyz frame alligned with the body (see frame used in robotran). The last 9 data are the rotation matrix giving the orientation in space (it can then be converted in the parameters of your choice).
   * force torque sensor (FT_Rfoot & FT_Lfoot N, Nm): the first data are forces xyz, the 3 next are the moment xyz.
  *  base pose (waist pos m, rad 6x1 vector) : the 3 first data are the xyz position (m) the last 3 data are the orientation (euler angle around x,y,z successively)
  *  clock (t s):


### **“Error evaluating ‘StopFcn’ callback of SubSystem block (mask) ‘dirdyna_walkman_robotran/To MBS anim file’. Undefined function or variable ‘model_name’.”**

Before starting the Simulink simulation you have to run the script **init.m**. otherwise you can fix the error writing 

`model_name= 'dirdyna_walkman_robotran'`

in the command window.



### **How to visualize the 3D animation with robotran.**

Open the file **walkman_robotran/dataR/walkman_robotran.mbs** with Robotran. Then click on “Animate 3D model” and open the file **walkman_robotran/animationR/simdir.anim**.