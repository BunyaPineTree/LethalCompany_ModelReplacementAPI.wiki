# Using the ModelReplacementAPI Unity Workflow
After seeing that the boneMap.json method was simply too cumbersome and confusing for some, and also that there was little chance of non-humanoid character mods working well, it was decided to get rid of the bonemaps and switch over to a system that leverages Unity Humanoid Model systems instead. To facilitate this we have made a basic package manager accessible workflow that can automatically configure a model, allow for adjustments, and build it into an assetbundle for use in your project. 

Requirements
-
* The [Unity 2022.3.9f1 editor](https://unity.com/releases/editor/whats-new/2022.3.9)
* [Git installed.](https://git-scm.com/downloads)
* A rigged 3D model with human shaped armature, preferably as FBX

Workflow and Model Setup
-
After you have installed the unity editor and created a new 3D HDRP project, (it is important that it is HDRP) enter the package manager via the `Window/Package Manager` button on your taskbar. Click on the + in the upper left, and click `Add package from git URL..`
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img201.png">
</p>


Enter `https://github.com/BunyaPineTree/LethalCompany_ModelReplacementSDK.git#upm` and click Add. This will import the ModelReplacementSDK package into your unity project. 

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img1.png">
</p>

You can now import your 3D model by dragging it into the Assets section, or any folders therein. Don't forget to fix all of its materials and textures. 

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img2.png">
</p>

After that ensure your model has a humanoid avatar by clicking on the FBX you imported in the assets section and going to the Rig tab in the inspector window. 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img3.png">
</p>

Select the settings `Animation Type: Humanoid` and `Avatar Definition: Create From This Model` and click Apply. Finally, click Configure to enter the humanoid avatar inspector. 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img4.png">
</p>

Ensure that all of your bones are correctly mapped to the avatar. In the Scout's case the head wasn't mapped correctly, and required correction. 

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img5.png">
</p>

Additionally, ensure that your model is in a T-pose (rather than A-Pose) with palms facing downwards. Your model's rotation offsets will have a higher fidelity the closer your mode's T-Pose is to the Scavenger's.

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img202.png">
</p>

Once finished click Apply and exit. Drag your model out of the hierarchy view back into the Assets section to create a new prefab of your model. Preparation is complete and you can now configure your model for use in ModelReplacementAPI. Select your model's prefab in the hierarchy view and click `ModelReplacementAPI/Setup Model`.

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img6.png">
</p>

This will do the following
* Places a `ModelReplacementAPI Properties` component on your model, it can be found next to the animator.
* Places a `Rotation Offset` component on each HumanBodyBone on your model (these are the same bones as in your humanoid avatar) so long as it has a corresponding bone on the base game player model.  
* Instantiates two different version of the base game player prefab, and a circular base and indicator to help in positioning your model. 
* Rescales your model to the same height as the base game player prefab.
* Automatically sets position offset and rotation offsets for all of the human bones on your model.
* __**(Note that these images were taken before we learned how to map hand rotations correctly. Your model's hands should not look like this, but the vast majority of this guide is still relevant.)**__
 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img7.png">
</p>

At this point you can manually
* Set any rotation offsets that weren't automatically set well via scripts, or change your character's position offset.
* Position the item's position to be properly held in your hand. It is likely that you will have to see the results in game to fine tune this.  

This can be achieved in the following ways:

* When you have the gameobject that holds the `ModelReplacementAPI Properties` component selected, the handles are overridden to set player model and item offsets.  

  * When in position mode, you can adjust the model's positional offset and the item's positional offset. 

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img8.png">
</p>

  * ~~When in rotation mode, you can adjust the item's rotational offset.~~ Item rotation offsets are currently disabled, however item rotation is managed via script in game. In the future we may set item specific rotation offsets for fine tuning. 

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img9.png">
</p>

  * When in scale mode, you will be able to adjust your model's scale in proportion to the scavenger.

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img10.png">
</p>

  * Note that offsets can always be set manually in the `ModelReplacementAPI Properties` component

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img11.png">
</p>

* To adjust bone rotation offsets, navigate to the bone you want to adjust in the Hierarchy view and rotate it with the overridden rotation handle, or set it manually in the `Rotation Offset` component if the handle doesn't work well for your model.

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img12.png">
</p>

**(This section has been outdated since we figured out how to map hand rotations, but may still be useful so I will leave it in)**
-
* Adjusting hand bone rotations is done in the same way as all others, but requires special note. If you click on the `Render Player` bool on your `ModelReplacementAPI Properties` component it will render the player prefab whose pose you are copying. You want your hands and fingers to have the same orientation as the copied player model's hands, with palms facing forward and thumbs upwards.
  * Despite the fact that the third segment of your fingers will not have have a `Rotation Offset`(Because the base game model only has two segments) you may still need to modify its rotation to make things work. 
  * Note that if your unity project does not have HDRP shaders setup the player prefab, and item, will be purple

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img13.png">
</p>

  * As a tip, in my experience whatever is wrong with one finger is wrong with all of them. You can modify all of your fingers on a hand at once by manually editing the `Rotation Offset` to see what works, though the thumb will likely be different. 

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img14.png">
</p>

* After you are satisfied with your model's hands you can enter play mode to see how they will look in game 

<p align="center">
  <img width="40%" height="40%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img15.png">
<img width="40%" height="40%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img16.png">
</p>



* The player is going to take on a wonky pose in play mode, but you can click 'Render Player` to verify that your model replacement is in the same pose. Note that changes made in play mode do not carry over after you exit play mode. 

Packaging for use in Visual Studio
-
Finally it is time to put your model in an assetbundle. The unitypackage comes built in with the ability to create them, so there is no need to download an additional script. 
On your `ModelReplacementAPI Properties` component fill in your Asset Bundle Name, and add something (like Prefab) to the end of your Asset Name to ensure there are no collisions when you access it in your mod. After that is done click the build assetbundles button. 

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img17.png">
</p>

Your assetbundle will be placed in `Assets/AssetBundles`, and your configured prefab will be placed in `Assets/ModelReplacementSDK/AssetsToBuild`
See [the page on Visual Studio](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/Project-Setup) for a brief walkthrough on how to use your assetbundle in the example project. 
 






