The following outlines what BHoM type that corresponds to each of the MidasCivil types supported

## Elements

|BHoM type | MidasCivil type | Notes | Implementation |
|:---|:---|:---|:---|
| Node | Node| | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| Bar  | Element| Beam element| <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| FeMesh | Element | Planar element | <ul><li>[x] Create</li><li>[x] Read </li><li>[ ] Update</li><li>[x] Delete </li></ul>  | 
| RigidLink | Rigid Link |  | <ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 


## Properties

|BHoM type | Midas type | Notes | Implementation |
:---|:---|:---|:---|
| Material | Isotropic Material | See material type for more details | <ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |  
| ISectionProperty | Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| SurfaceProperty | Thickness | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| LinkConstraint | Elastic Link | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Material type
|BHoM Type | MidasCivil Type | Notes | Implementation |
|:---|:---|:---|:---|
| Material (Concrete) | Material (Concrete) | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Material (Steel) | Material (Steel) | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| Material (General) | Material (User Defined) | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 


## Section Properties
### Steel Sections
|BHoM Type | MidasCivil Type | Notes | Implementation |
|:---|:---|:---|:---|
| RectangleProfile | Solid Rectangle Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BoxProfile | Box Section | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  |  
| FabricatedBoxProfile | Value Box Section|  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| CircleProfile| | Solid Circle Section ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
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

### Concrete Sections
|BHoM Type | MidasCivil Type | Notes | Implementation |
:---|:---|:---|:---|
| CircularProfile | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| FreeFormProfile | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| RectangleProfile | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| SectionFromProfile | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| TProfile | _NotImplemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 

## Loading

|BHoM Type | MidasCivil Type | Notes | Implementation|
:---|:---|:---|:---|
| Loadcase | Static Load Case| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| LoadCombinations | Load Combinations| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| GravityLoad | Self Weight | Applied to all elements in the model irrespective of what elements are specified |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| PointForce | Nodal Load ||<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| PointDisplacement | Specified Displacement |  |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointAcceleration | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| PointVelocity | _Not Implemented_ | |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarUniformlyDistributedLoad | Element Beam Load - Uniform Loads / Moments | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BarVaryingDistributedLoad | Element Beam Load - Uniform Loads / Moments | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BarPointLoad | Element Beam Load - Concentrated Forces / Moments| |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| BarPrestressLoad | Prestress Beam Loads | _NotImplemented_ |<ul><li>[ ] Create</li><li>[ ] Read </li><li>[ ] Update</li><li>[ ] Delete </li></ul>  | 
| BarTemperatureLoad | Element Temperatures |  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| AreaUniformlyDistributedLoad | Pressure Load|  |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 
| AreaTemperatureLoad | Element Temperatures | |<ul><li>[x] Create</li><li>[x] Read </li><li>[x] Update</li><li>[x] Delete </li></ul>  | 

## Results

|BHoM Type | MidasCivil Type | Default Axis |Notes | Implementation |
:---|:---|:---|:---|:---|
| NodeReaction | Reaction | | | <ul><li>[ ] Read </li></ul>  | 
| NodeDisplacement | Displacements | | | <ul><li>[ ] Read </li></ul>  | 
| BarForce | Beam Force  | | | <ul><li>[ ] Read </li></ul>  | 
| BarDeformation | Displacements | | | <ul><li>[ ] Read </li></ul>  | 
| BarStress | Beam Stress| | | <ul><li>[ ] Read </li></ul>  | 
| BarStrain | _NotImplemented_ | | | <ul><li>[ ] Read </li></ul>  | 
| MeshResults | _NotImplemented_ | - | | <ul><li>[ ] Read </li></ul>  | 
| GlobalReactions | Reaction | | | <ul><li>[ ] Read </li></ul>  | 
| ModalDynamics | _NotImplemented_ | - | | <ul><li>[ ] Read </li></ul>  | 