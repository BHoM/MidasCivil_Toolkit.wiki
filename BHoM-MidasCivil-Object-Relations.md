The following outlines what BHoM type that corresponds to each of the MidasCivil types supported

## Elements

|BHoM type | MidasCivil type | Notes | Implementation |
|:---|:---|:---|:---|
| Node | Node| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| Bar  | Element| Beam element| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| FeMesh | Element | Planar element | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| RigidLink | Rigid Link |  | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 


## Properties

|BHoM type | Midas type | Notes | Implementation |
:---|:---|:---|:---|
| Material | User defined material | See material type for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |  
| ISectionProperty | Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| SurfaceProperty | Thickness | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| LinkConstraint | Elastic Link | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Material
When a material is pushed to MidasCivil, a user defined material will be created irrespective of the type provided (except for Steel and Concrete). When the material object is pulled from MidasCivil, the type will default to GenericIsoptropic or GenericOrthotropic unless they were defined as steel or concrete.
|BHoM Type | Lusas Type | Notes | Implementation |
|:---|:---|:---|:---|
| Steel | Steel | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Concrete | Concrete | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Timber | User defined| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Aluminium | User defined ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GenericIsoptropic | User defined | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GenericOrthotropic | User defined | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 


## Section Properties
### Steel Sections
|BHoM Type | MidasCivil Type | Notes | Implementation |
|:---|:---|:---|:---|
| RectangleProfile | Solid Rectangle Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BoxProfile | Box Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |  
| FabricatedBoxProfile | Value Box Section|  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| CircleProfile| Sold Circle Section ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |
| TubeProfile | Pipe Section ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| IProfile| I-Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GeneralisedTProfile | _NotImplemented_ | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FabricatedIProfile | Value I Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| AngleProfile| Angle Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |  
| ChannelProfile | Channel Section |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ZProfile | _NotSupported_ |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeneralisedFabricatedBoxProfile | Value Box Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| FreeformProfile | _NotSupported_ | | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| KiteProfile | _NotSupported_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

### Sections
|BHoM Type | MidasCivil Type | Notes | Implementation |
:---|:---|:---|:---|
| SteelSection| Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| ConcreteSection| Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TimberSection| Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| AluminiumSection| Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GenericSection| Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Loading
|BHoM Type | MidasCivil Type | Notes | Implementation|
:---|:---|:---|:---|
| Loadcase | Static Load Case| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| LoadCombinations | Load Combinations| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GravityLoad | Self Weight | Applied to all elements in the model irrespective of what elements are specified |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| PointForce | Nodal Load ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| PointDisplacement | _Not Implemented_ |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | Element Beam Load - Uniform Loads / Moments | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BarVaryingDistributedLoad | Element Beam Load - Uniform Loads / Moments | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BarPointLoad | Element Beam Load - Concentrated Forces / Moments| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BarPrestressLoad | Prestress Beam Loads | _NotImplemented_ |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | Element Temperatures |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| AreaUniformlyDistributedLoad | Pressure Load|  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| AreaUniformTemperatureLoad | Element Temperatures | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| AreaDifferentialTemperatureLoad | Element Temperatures | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| ContourLoad | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| GeometricalLineLoad | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Results
Please note MidasCivil does not currently support the conversion of results to SI units, this has been raised here [#207](https://github.com/BHoM/MidasCivil_Toolkit/issues/207).
|BHoM Type | MidasCivil Type | Default Axis |Notes | Implementation |
:---|:---|:---|:---|:---|
| NodeReaction | Reactions | Global | Export "Reaction" Excel file | <ul><li>[x] Read </li></ul>  | 
| NodeDisplacement | Displacements | Global | Export "Displacement" Excel file | <ul><li>[x] Read </li></ul>  | 
| BarForce | Beam Force  | Local | Export "Beam force" Excel file | <ul><li>[x] Read </li></ul>  | 
| BarDeformation | _NotImplemented_  | Global| | <ul><li>[ ] Read </li></ul>  | 
| BarStress | Bean Stress  | Local | Export "Beam Stress" Excel file | <ul><li>[x] Read </li></ul>  | 
| BarStrain | _NotImplemented_  | Local | | <ul><li>[ ] Read </li></ul>  | 
| MeshDisplacement | _NotImplemented_  | Global | | <ul><li>[ ] Read </li></ul>  | 
| MeshForce | Plate Force (Unit Length)  | Local | Export "Plate Force (Unit Length)" Excel file | <ul><li>[x] Read </li></ul>  | 
| MeshStress | _NotImplemented_  | Local | | <ul><li>[ ] Read </li></ul>  | 
| MeshVonMises | _NotImplemented_ | Local | | <ul><li>[ ] Read </li></ul>  | 
| GlobalReactions | _NotImplemented_ | Global | | <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics | _NotImplemented_ | - | | <ul><li>[ ] Read </li></ul>  | 