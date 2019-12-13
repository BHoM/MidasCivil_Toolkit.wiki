### Usage
The MidasCivil Adapter does not use an API, instead text files are produced. The files need to be loaded in using MidasCivil's MCT Command Shell. The following method can be used to combine text files: 
`BH.Engine.MidasCivil.Computer.CombineTextFiles(filepath, types, active)`

### Properties
#### SurfaceProperty
Thickness properties in MidasCivil do not have a name. When the SurfaceProperty is read, it is assigned the name "t = `panel.SurfaceProperty.Thickness()`m". This is required to invoke the comparer and to avoid duplicates occuring.

Thickness objectives in MidasCivil now own a name property from MidasCivil 2020 (v8.8.5) onwards as detailed in https://github.com/BuroHappoldEngineering/MidasCivil_Toolkit/issues/141. This is available in the MCT Command Shell but not in the user interface (UI).

### Loads
#### GravityLoad
When a GravityLoad object is Pushed, it will be applied to all objects irrespective of what objects are specified in the load.

#### BarDistributedLoad/BarVaryingDistributedLoad/BarPointForce
The distance used on a BarDistributedLoad BarVaryingDistrbutedLoad BarPointForce all use parametric distances when Pushed or Pulled to Midas. The MidasCivil_Toolkit has no way of distinguishing whether the object Pulled from MidasCivil_Toolkit is using an absolute or parametric distance, therefore users must always use parametric distances to comply with the BHoM objects.




