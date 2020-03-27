## Using the MidasCivil_Adapter
### Folder Structure 
To use the MidasCivil_Adapter you will need an `.mcb` file (this can be empty) saved in a separate folder. We recommend a separate folder for each model so you can store the `.mcb`, `.mct` and any associated results. 

![MidasCivilFolderStructure](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/MidasCivil_Toolkit/FolderStructure.PNG)

We recommend exporting the `.mct` file, even if the `.mcb` file is blank. This will take in to account any existing objects in your model when you push. Also, it automatically allows the Adapter to recognise what version of MidasCivil you are using. Here is how to export an `.mct` file:

![MCTExport](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/MidasCivil_Toolkit/MidasCivilMCTExport.gif)

### Adapter
The Adapter requires you to point to a `.mcb` file. As the Adapter does not use an API it is not required when Pushing and Pulling objects. However, we feel it is useful to have a session of MidasCivil open with the file you intend to Push objects too. 

Running the adapter will read the `.mct` file and breakdown all the sections in to individual text files:

![MidasCivilRunAdapter](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/MidasCivil_Toolkit/MidasCivilRunAdapter.gif)
When pushing objects the adapter will read the current `.txt` file before pushing or create a new .txt file.

### Version
Best practice is to export an `.mct` file and let the Adapter determine the version of MidasCivil you are using.

Otherwise, the version can be overridden at Adapter level using the constructor.

Lastly, if an `.mct` file is not provided, and the version is not overridden then a default version will be assumed.

### Combining Text Files
When pushing models lots of individual .txt files can be generated. Therefore, it is convinient to combine them all so that a single file can be loaded in to MidasCivil. The method is:
`BH.Engine.MidasCivil.Compute.CombineTextFiles(filepath, types, active)`

Note: The filepath is the `.mcb` file, and not the Adapter object:

![CombineTextFiles](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/MidasCivil_Toolkit/CombineTextFiles.PNG)

### Loading an .mct file to MidasCivil
![MidasCivilLoadMCT](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/MidasCivil_Toolkit/MidasCivilLoadMCT.gif)

## Adapter Specific Features
### Properties
#### SurfaceProperty
Thickness properties in MidasCivil do not have a name. When the SurfaceProperty is read, it is assigned the name "t = `panel.SurfaceProperty.Thickness()`m". This is required to invoke the comparer and to avoid duplicates occuring.

Thickness objectives in MidasCivil now own a name property from MidasCivil 2020 (v8.8.5) onwards as detailed in https://github.com/BuroHappoldEngineering/MidasCivil_Toolkit/issues/141. This is available in the MCT Command Shell but not in the user interface (UI).

### Loads
#### GravityLoad
When a GravityLoad object is Pushed, it will be applied to all objects irrespective of what objects are specified in the load.

#### BarDistributedLoad/BarVaryingDistributedLoad/BarPointForce
The distance used on a BarDistributedLoad BarVaryingDistrbutedLoad BarPointForce all use parametric distances when Pushed or Pulled to Midas. The MidasCivil_Toolkit has no way of distinguishing whether the object Pulled from MidasCivil_Toolkit is using an absolute or parametric distance, therefore users must always use parametric distances to comply with the BHoM objects.

### Pulling Results
To pull results from MidasCivil there some manual steps that must be carried out first:
1. Display all results in MidasCivil.
2. Export to Excel, do not change the file name.
3. Save file to the same folder as the .mcb file.
![Pull results from MidasCivil_Toolkit](https://github.com/BuroHappoldEngineering/BuroHappold_documentation/blob/master/Videos/MidasCivil_Toolkit/PullResults.gif)

