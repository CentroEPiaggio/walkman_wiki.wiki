In this page we show you how to apply an external force sensor to your WALKMAN model (i.e., to apply an external wrench). In this example, an external force sensor on the waist will be added.

1. Open MBSysPad and add a F sensor in the point you want.
2. An F appears on the point you clicked. Click on it and edit its properties as desired. Rename it as Waist_force.
3. Generate the corresponding symbolic equations, specifying "Simulink" as language. This generates a new symbolic routine for the ext_forces.
4. Generate the new list of id (you should see new id's for the new Force sensors).
*  Compile the project in walkman_robotran/StandaloneC/src/other/user_models.
*  Run the executable as "Gen_mds_user user_all_id"
adapt the file walkman_robotran/StandaloneC/src/project/user_files/user_ExtForces. Just before the end you can add something like "if(ixF == YOUR_NEW_F_ID)  {SWr[3] = 30;}" to add a constant force in the Z direction.
```
cd Documents/MBProjects/walkman_robotran/StandaloneC/
mkdir build
cd build
cmake ..
make

```