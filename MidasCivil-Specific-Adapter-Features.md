### Properties
#### SurfaceProperty
Thickness properties in MidasCivil do not have a name. When the SurfaceProperty is read, it is assigned the name "t = `panel.SurfaceProperty.Thickness()`m". This is required to invoke the comparer and to avoid duplicates occuring.

### Loads
#### GravityLoad
When a GravityLoad object is Pushed, it will be applied to all objects irrespective of what objects are specified in the load.

#### BarDistributedLoad/BarVaryingDistributedLoad/BarPointForce
The distance used on a BarDistributedLoad BarVaryingDistrbutedLoad BarPointForce all use parametric distances when Pushed or Pulled to Midas. The MidasCivil_Toolkit has no way of distinguishing whether the object Pulled from MidasCivil_Toolkit is using an absolute or parametric distance, therefore users must always use parametric distances to comply with the BHoM objects.




