# Using the ModelReplacementAPI Unity Workflow
After seeing that the boneMap.json method was simply too cumbersome and confusing for some, and also that there was little chance of non-humanoid character mods working well, it was decided to get rid of the bonemaps and switch over to a system that leverages Unity Humanoid Model systems instead. To facilitate this I have made a basic unity package that can configure a model, allow for adjustments, and build it into an assetbundle for use in your project. 

Requirements
-
* The [Unity 2022.3.9f1 editor](https://unity.com/releases/editor/whats-new/2022.3.9)
* The [ModelReplacementAPI unitypackage](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/releases/tag/Release/Latest)
* A rigged 3D model with human shaped armature, preferably as FBX

Using the unitypackage
-
After you have installed the unity editor and created a new 3D project, drag the unitypackage at the link into your project's assets section and import everything. Two things of note after this is the new button on the toolbar and the ModelReplacementAPI folder, which is where your prefabs will be stored after you build them into an assetbundle.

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

Once finished click Apply and exit. Drag your model out of the hierarchy view back into the Assets section to create a new prefab of your model. Preparation is complete and you can now configure your model for use in ModelReplacementAPI. Select your model's prefab in the hierarchy view and click `ModelReplacementAPI/Setup Model`.

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img6.png">
</p>

This will do the following
* Places a `ModelReplacementAPI Properties` component on your model, it can be found next to the animator.
* Places a `Rotation Offset` component on each HumanBodyBone on your model (these are the same bones as in your humanoid avatar) so long as it has a corresponding bone on the base game player model.  
* Instantiates two different version of the base game player prefab, and a circular base and indicator to help in positioning your model. 
* Rescales your model to the same height as the base game player prefab.
* Automatically sets rotation offsets for all of the human bones on your model, excluding the hands, which are invariably messed up by this process.
 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img7.png">
</p>

At this point your model will require additional setup that I haven't been able to reliably make scripts for. You will have to: 
* Set your character's position offset such that they are standing on the platform, with the center indicator going through the approximate centermost position of their body
* Set any rotation offsets that weren't automatically set well via scripts.
* Set the rotation offsets for your hands and fingers. 
* Position the item to be properly held in your hand. 

This can be done in the following ways:

* When you have the gameobject that holds the `ModelReplacementAPI Properties` component selected, the handles are overridden to set player model and item offsets.  

  * When in position mode, you can adjust the model's positional offset and the item's positional offset. 

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img8.png">
</p>

  * When in rotation mode, you can adjust the item's rotational offset.

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img9.png">
</p>

  * When in scale mode, you will be able to adjust the model's scale in proportion to the base game player model, but this doesn't work at the moment and will mess up your model so don't do it. 

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img10.png">
</p>

  * Note that these handles don't work correctly for all models for reasons unknown to me. If your model doesn't work with them, you can always set your offsets manually in the `ModelReplacementAPI Properties` component

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img11.png">
</p>

* To adjust bone rotation offsets, navigate to the bone you want to adjust in the Hierarchy view and rotate it with the overridden rotation handle, or set it manually in the `Rotation Offset` component if the handle doesn't work well for your model.

<p align="center">
  <img  src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img12.png">
</p>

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

Finally it is time to put your model in an assetbundle. The unitypackage comes build in with the ability to create them, so there is no need to download an additional script. 
On your `ModelReplacementAPI Properties` component fill in your Asset Bundle Name, and add something (like Prefab) to the end of your Asset Name to ensure there are no collisions when you access it in your mod. After that is done click the build assetbundles button. 

<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img17.png">
</p>

Your assetbundle will be placed in `Assets/AssetBundles`, and your configured prefab will be placed in `Assets/ModelReplacementAPI/AssetsToBuild`
 






