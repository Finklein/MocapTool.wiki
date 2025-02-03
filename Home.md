# Mocap Tool for Blender

![Header image with dancing rigs](https://github.com/Finklein/MocapTool/blob/main/img/header.PNG)
This plugin's goal is to help transfer motion capture data to a desired rig inside Blender. It's more of a test than a viable plugin since it uses an unoptimized method for the motion capture data clean up. It was created as a project for my Master studies.

[Constraint-based motion adaptation](https://onlinelibrary.wiley.com/doi/epdf/10.1002/%28SICI%291099-1778%28199804/06%299%3A2%3C65%3A%3AAID-VIS176%3E3.0.CO%3B2-Z) by Gleicher was modified and used for this plugin.

## How it works:

### Transfering the motion capture data onto an existing rig
Firstly the motion capture rig's rotations are transfered onto the own target FK-Rig. Then the target rig's hip is moved to the same location as the motion capture rig's hip. Then the target FK-rig's global hand and feet locations are transfered onto the target's IK-rig. All the other Bones inside the IK-Rig are given the FK-rig's rotations. Now we have a rig where hand and feet can be corrected independently of the rest of the body. 

### Transfered mocap data optimization
This optimization's target is the IK-rig onto which we previously transfered the motion capture data. Now we define an optimization function with weighted constraints. To minimize this function scipy.optimize.minimize is used. For now only the hand and feet can be optimized.
The function used is the following:
![](https://github.com/Finklein/MocapTool/blob/main/img/formula_1.PNG)

## Limitations:

The bone rolls of the motion capture skeleton and the target skeleton need to match otherwise the animation will not be transfered correctly and body parts may be weirdly rotated.


