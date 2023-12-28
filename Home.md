# Welcome to the LethalCompany_ModelReplacementAPI wiki!

* For a guide on using the unity workflow See [Using the Unity Workflow](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/Using-the-Unity-Workflow)

* For a very brief guide on how to use your assetbundle to refactor the miku example mod, see [Project Setup](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/Project-Setup)

* For documentation on the API see [ModelReplacementAPI-Methods-and-Functionality](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/ModelReplacementAPI-Methods-and-Functionality)

* For a list of example projects, [see this page.](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/Examples)

Frequently Asked Questions
-
Q: Why am I getting these errors? 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img203.png">
</p>

A: Your project doesn't have a reference to ModelReplacementAPI. Make sure a copy of the most recent `ModelReplacementAPI.dll` is in your VS project directory, and these lines are in your .csproj's reference ItemGroup
```xml
<Reference Include="ModelReplacementAPI">
  <HintPath>ModelReplacementAPI.dll</HintPath>
</Reference>
```

If you want to work on a fork of ModelReplacementAPI alongside your mod, make sure you have these lines in your .csproj instead, and that the ModelReplacementAPI project is loaded alongside your mod's project in the correct directory.

```xml
<ItemGroup>
  <ProjectReference Include="..\ModelReplacementAPI\ModelReplacementAPI.csproj" />
</ItemGroup>
```


Q: Why am I getting these errors? 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img204.png">
</p>

A: Your project's ModelReplacementAPI project has an incorrect lethal company path. By default the path is:
```xml
<LethalCompanyPath>C:\Program Files (x86)\Steam\steamapps\common\Lethal Company\</LethalCompanyPath>
```
but you will have to change this in the .csproj if your location is different. If you aren't running a fork delete the ModelReplacementAPI project and simply reference `ModelReplacementAPI.dll` instead. 


Q: Why am I getting these errors? 
<p align="center">
  <img width="90%" height="90%" src="https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/blob/main/Wiki_Img/img205.png">
</p>

A: Your project's ModelReplacementAPI project doesn't have a Libraries folder with dlls for supported soft-dependencies next to the ModelReplacementAPI folder. If you aren't running a fork delete the ModelReplacementAPI project and simply reference `ModelReplacementAPI.dll` instead. 
