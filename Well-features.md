# 1. Scaling of source and sink terms

## Concept

Heterogeneities in the vicinity of a well have an impact on the flow distribution along the well screen. Therefore, this feature modifies source and sink terms according to the permeability (in horizontal, i.e. in x-direction) and temperature dependent dynamic viscosity in the neighboring elements:

![formula](https://user-images.githubusercontent.com/12182426/143490954-c7bd74fa-f63d-42bd-83b5-3ad7fcb15317.png)

## Use

Add the keyword $SCALING to the #SOURCE_TERM instance in the ST-FILE (example well/polylineWell_perm):

#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp; LIQUID_FLOW<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  PRESSURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL_COLD<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN  -1e-4<br/>
&ensp; $SCALING<br/>
&emsp;   1 1 ; mode:  0 equaly (default), 1 with permeability (x-direction), 2 with permeability (x-direction) and viscosity<br/>
&emsp;&emsp;&emsp; ;  verbosity: 0 no output , 1 std output<br/>

There are two modi implemented. In mode 1 the distribution of the source / sink term is calculated only once and in mode 2 in each iteration of the LIQUID_FLOW process. The mode 2 is taken to consider temperature variations with time in the viscosity.
The total sink term (in m²/s) has in this example an absolute value of 1e-4 m/s times the length of the polyline. In order to monitor the calculation, set the verbosity to 1.

**Example folder:**<br/>
&ensp;well/polylineWell_perm<br/>
&ensp;well/polylineWell_permvisc<br/>

## Restrictions

**Processtypes:**<br/>
&ensp;LIQUID_FLOW, with HEAT_TRANSPORT in mode 2<br/>
**Geotypes:**<br/>
&ensp;POLYLINE<br/>
**Configurations:**<br/>
&ensp;OGS_FEM<br/>&ensp;OGS_FEM_SP<br/>&ensp;OGS_FEM_MKL<br/>&ensp; OGS_FEM_MPI<br/>

# 2. Copying temperatures as boundary conditions

## Concept

Sometimes the temperature at certain location is given by a temperature at another location. Therefore, this feature allows to copy temperatures as boundary conditions.

## Use

Provide the location of the vlues to be copied with the keyword $CONNECTED_GEOMETRY in the #BOUNDARY_CONDITION instance in the BC-File (example well/polyline_BCcoupled):

#BOUNDARY_CONDITION<br/>			
&ensp; $PCS_TYPE<br/>
&emsp;  HEAT_TRANSPORT<br/>
&ensp; $PRIMARY_VARIABLE<br/> 
&emsp;  TEMPERATURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL_WARM<br/>
&ensp; $CONNECTED_GEOMETRY<br/>
&emsp;  POLYLINE WELL_COLD<br/>
&ensp; $DIS_TYPE<br/>
 &emsp; CONSTANT 0  ; offset<br/>
&ensp; $AVERAGE_MODE<br/>
&emsp;   2  1  ; average_mode:  0 equal, 1 with node area, 2 with LIQUID_FLOW sink term (values must be kept there)<br/>
&emsp;&emsp;&emsp;         ; verbosity 0, 1<br/>

The temperatures are averaged along the POLYLINE called WELL_COLD. In mode 0 (default), the temperature at each node has equal weight. In mode 1 the weight depends on the portion of the POLYLINE associated to the node. In mode 2, the weight is given by a source / sink term in the LIQUID_FLOW process. 

When using mode 2, take care to provide the source / sink term values to the boundary condition with the keyword $KEEP_VALUES in the #SOURCE_TERM instance (ST-FILE) as:

#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp; LIQUID_FLOW<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  PRESSURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL_COLD<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN  -1e-4<br/>
&ensp; $SCALING<br/>
&emsp;   2 1 ; mode:  0 equaly (default), 1 with permeability (x-direction), 2 with permeability (x-direction) and viscosity<br/>
&emsp;&emsp;&emsp;        ; verbosity: 0 no output , 1 std output<br/>
&ensp; $KEEP_VALUES<br/>

**Example folder:**<br/>
&ensp;well/polylineWell_BCcoupledWellString<br/>
&ensp;well/polylineWell_BCcoupled<br/>

## Restrictions

**Processtypes:**<br/>
&ensp;HEAT_TRANSPORT<br/>
**Geotypes:**<br/>
&ensp;POLYLINE<br/>
**Configurations:**<br/>
&ensp;OGS_FEM<br/>&ensp;OGS_FEM_SP<br/>&ensp;OGS_FEM_MKL<br/> &ensp;OGS_FEM_MPI<br/>

