# Mocap Tool for Blender

![Header image with dancing rigs](https://github.com/Finklein/MocapTool/blob/images/img/header.PNG)
This plugin's goal is to help transfer motion capture data to a desired rig inside Blender. It's more of a test than a viable plugin since it uses an unoptimized method for the motion capture data clean up. It was created as a project for my Master studies.

[Constraint-based motion adaptation](https://onlinelibrary.wiley.com/doi/epdf/10.1002/%28SICI%291099-1778%28199804/06%299%3A2%3C65%3A%3AAID-VIS176%3E3.0.CO%3B2-Z) by Gleicher was modified and used for this plugin.

## How it works:

### Transfering the motion capture data onto an existing rig
Firstly the motion capture rig's rotations are transfered onto the own target FK-Rig. Then the target rig's hip is moved to the same location as the motion capture rig's hip. Then the target FK-rig's global hand and feet locations are transfered onto the target's IK-rig. All the other Bones inside the IK-Rig are given the FK-rig's rotations. Now we have a rig where hand and feet can be corrected independently of the rest of the body. 

### Transfered mocap data optimization
This optimization's target is the IK-rig onto which we previously transfered the motion capture data. Now we define an optimization function with weighted constraints. To minimize this function scipy.optimize.minimize is used. For now only the hand and feet can be optimized.
The function used is the following:
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_1.PNG)
In the following the functions's different parts are explained.

### To make the hands and feet snap to the motion capture positions is ensured as follows
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_2.PNG)
* $`\left(\vec{\alpha}\right)\in\mathbb{R}^3`$ controls how much the hands and feet follow the motion capture input   
* $`\vec{f}_{o,l}`$ mocap data's left hand or foot   
* $`\vec{f}_{o,r}`$ mocap data's right hand or foot   
* $`\vec{f}_{p,l}\left(\vec{x}\right)`$ own IK-Rig's left hand or foot   
* $`\vec{f}_{p,r}\left(\vec{x}\right)`$ own IK-Rig's right hand or foot   
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_2_example.PNG)

### Keeping the same distance between hand and feet as present in the motion capture data
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_3.PNG)
- $\beta \in \mathbb{R}$ 
- $`\vec{f}_{o,l}`$ mocap data's left hand or foot 
- $`\vec{f}_{o,r}`$ mocap data's right hand or foot 
- $`\vec{f}_{p,l}\left(\vec{x}\right)`$ own IK-Rig's left hand or foot
- $`\vec{f}_{p,r}\left(\vec{x}\right)`$ own IK-Rig's right hand or foot 

![](https://github.com/Finklein/MocapTool/blob/images/img/formula_3_1_example.PNG)
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_3_2_example.PNG)

### The bones' stretchfactor when trying to follow the mocap data
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_4.PNG)
- $\gamma \in \mathbb{R}$ 
- $`\vec{h}_{p,l}\left(\vec{x}\right)`$ left IK foot or hand bone's head position
- $`\vec{t}_{p,lp}\left(\vec{x}\right)`$ left IK foot or hand bone former parent's tail position
- $`\vec{h}_{p,r}\left(\vec{x}\right)`$ right IK foot or hand bone's head position
- $`\vec{t}_{p,rp}\left(\vec{x}\right)`$ right IK foot or hand bone former parent's tail position

![](https://github.com/Finklein/MocapTool/blob/images/img/formula_4_example.PNG)

### Mocap data and own IK-Rig angle comparison 
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_5.PNG)  
- $\zeta \in \mathbb{R}$ decides how strongly the IK Rig's angles resemble the mocap data   
- $d$ function which calculates the angles between the mocap data's and IK-rig's two rotation vectors   
- $`\vec{r}_{o,l}`$ left mocap data foot or hand bone's rotations   
- $`\vec{r}_{p,l}\left(\vec{x}\right)`$ left IK foot or hand bone's rotations   
- $`\vec{r}_{o,r}`$ right mocap data foot or hand bone's rotations   
- $`\vec{r}_{p,r}\left(\vec{x}\right)`$ right IK foot or hand bone's rotations   

![](https://github.com/Finklein/MocapTool/blob/images/img/formula_5_1_example.PNG)
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_5_2_example.PNG)

[Video demonstrating the use of beta](https://youtu.be/elAt6WQb19s)

### Smoothing the result
![](https://github.com/Finklein/MocapTool/blob/images/img/formula_6.PNG)
- $`\left(\vec{\theta}\right) \in \mathbb{R^3}`$ and $`\left(\vec{\theta}\right) = max\alpha - \vec{\alpha}`$ ensures that the mocap data influence increases when the FK-data influence diminishes
- $`\vec{f}_{i,l}`$ FK-rig's left hand or foot position
- $`\vec{f}_{i,r}`$ FK-rig's right hand or foot position
- $`\vec{f}_{p,l}\left(\vec{x}\right)`$ IK-rig's left hand or foot position
- $`\vec{f}_{p,r}\left(\vec{x}\right)`$ IK-rig's right hand or foot position

Decides how rigirious the mocap data is followed. Smoothes the whole optimization function and prevents sudden jumps in the animation from frame to frame. Also prevents the optimizer from varying too strongly if one or more axis are excempt from the calculation.

[alpha usage example](https://youtu.be/IpBc7DQlOOo)  
[beta usage video](https://youtu.be/N9IohV0hOJM)   
[alpha with increasing zeta](https://youtu.be/JKNHVxT5ZcU)   
    
[FK-Retarget example dance](https://youtu.be/aykSxq4kPZ0)    
[IK-Retarget example without corrections](https://youtu.be/vU-ArkfKXxI)    
[IK-Retarget example of dynamic motion capture](https://youtu.be/eU7e28H5TNc)    

## Limitations:

The bone rolls of the motion capture skeleton and the target skeleton need to match otherwise the animation will not be transfered correctly and body parts may be weirdly rotated.


