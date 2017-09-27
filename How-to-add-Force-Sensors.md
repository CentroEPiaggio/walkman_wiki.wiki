In this page we show you how to apply an external force sensor to your WALKMAN model (i.e., to apply an external wrench). In this example, an external force sensor on the waist will be added.

# Preliminaries

Make sure you compiled the mbsysc package. This can be done with the following commands:

```
cd ~/.robotran/mbsysc/MBsysC/
mkdir build
cd build
cmake ..
make
sudo make install
```

# Modifying the MBS file

1. Open MBSysPad and add a F sensor in the point you want.
2. An F appears on the point you clicked. Click on it and edit its properties as desired. Rename it as you like, for instance RHand_force, see the image.

![image](https://github.com/CentroEPiaggio/walkman_wiki/blob/master/img/image_force_sens.png)

3. Generate the corresponding symbolic equations, specifying "Simulink" as language. This generates a new symbolic routine for the ext_forces. If you need C specific user files, also run `Tools->Generate Specific User Files->All`.
4. Generate the new list of id (you should see new id's for the new Force sensors).
To dot this, run the following commands
```
cd ~/Documents/MBProjects/walkman_robotran/StandaloneC/
mkdir build
cd build
cmake .. -DFLAG_GENERATE_VARSTATE=OFF
make Gen_mds_user
```
then you 
add something like "if(ixF == YOUR_NEW_F_ID)  {SWr[3] = 30;}" to add a constant force in the Z direction.
*  Run the executable as "Gen_mds_user user_all_id"
adapt the file walkman_robotran/StandaloneC/src/project/user_files/user_ExtForces. Just before the end you can 

```
cd ~/Documents/MBProjects/walkman_robotran/StandaloneC/build/src/other/user_models
./Gen_mds_user user_all_id
```

7. Now you can edit the code to generate your external force. E.g., to apply a constant force in the Z direction, add the following lines to 