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


# 3. Fluid and conductive heat transfer according to Peaceman

## Concept
 
The pressure at a well node in an aquifer is different from the bottom hole pressure in the well. 
This pressure difference can be taken to calculate a source / sink term for fluid transfer.

![peaceman_fluid](https://user-images.githubusercontent.com/12182426/160634078-350b79f6-73b4-4a8e-a75c-ea0a90b1e695.png)


The pressure difference depends on the element type and density around the well.
Due to this reason, the formula contains the equivalent radius.

![peaceman_discretization](https://user-images.githubusercontent.com/12182426/160631782-37784215-5eed-4146-8fff-ff1a035205e4.png)

This source / sink term can also be taken to simulate the conductive heat transfer between a well and an aquifer through the well lining (e.g. heat losses along the borehole above storage aquifers during heat injection):

![peaceman_heat](https://user-images.githubusercontent.com/12182426/160634096-57581d50-0bcf-48ce-a0b1-e39a52f0bc3d.png)

## Use

Add the keyword $BOREHOLE to the #SOURCE_TERM instance in the ST-FILE and use mode 0. 
The pressure / temperature in the well can be specified with the keyword $BOREHOLE_GIVEN_VALUE.
An example for conductive heat transfer reads
 
#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  HEAT_TRANSPORT<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  TEMPERATURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN 1<br/>
&ensp; $BOREHOLE<br/>
&emsp;  0 .1  1 ; mode 0 (conductive): well radius r_w, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>
&ensp; $BOREHOLE_GIVEN_VALUE<br/>
&emsp;  343.15 ; primary variable<br/>

It is also possible to calculate flow and heat transport in a well with line finite elements and connect them with this source / sink term to the aquifer.
Aquifer and borehole nodes with the same z-coordinate are connected with the keyword $CONNECTED_GEOMETRY.
An example for conductive heat transfer is given by

#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  HEAT_TRANSPORT<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  TEMPERATURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE AQUITARD_WARM<br/>
&ensp; $CONNECTED_GEOMETRY<br/>
&emsp;  POLYLINE BOREHOLE_AQUITARD_WARM<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN 1<br/>
&ensp; $BOREHOLE<br/>
&emsp;  0 0.1 1 ; mode 0 (conductive): well radius r_w, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>


## Restrictions

**Processtypes:**<br/>
&ensp;LIQUID_FLOW<br/>
&ensp;HEAT_TRANSPORT<br/>
**Geotypes:**<br/>
&ensp;POLYLINE<br/>
**Configurations:**<br/>
&ensp;OGS_FEM<br/>&ensp;OGS_FEM_SP<br/>&ensp;OGS_FEM_MKL<br/> &ensp;OGS_FEM_MPI<br/>
**Elements:**<br/>
&ensp;2D: Tri, Quad <br/>
&ensp;3D: Pris, Hex (both must be straight in z-direction)

# 4. Advective heat transfer

## Concept

Heat injection into an aquifer and heat extraction can be simulated with a source / sink term

![advection](https://user-images.githubusercontent.com/12182426/160632149-cd68961a-5573-4f43-a9ef-76205cdc7777.png)

## Use

Add the keyword $BOREHOLE to the #SOURCE_TERM instance in the ST-FILE and use mode 1. 
As above (Section 3. Conductive fluid and heat transfer according to Peaceman)
the keyword $BOREHOLE_GIVEN_VALUE or $CONNECTED_GEOMETRY can be uses.
An example reads


#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  HEAT_TRANSPORT<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  TEMPERATURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT 1 ; integration in LIQUID_FLOW ST, with $KEEP_VALUES<br/>
&ensp; $BOREHOLE<br/>
&emsp;  1  1 ; mode 0 (conductive): well radius r_w, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>
&emsp;           ; to use with $BOREHOLE_GIVEN_VALUE or with $CONNECTED_GEOMETRY<br/>
&ensp; $BOREHOLE_GIVEN_VALUE<br/>
&emsp; 10.<br/>

This requires a source / sink term in the LIQUID_FLOW process with the keyword $KEEP_VALUES to provide a fluid flux Q, such as:

#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  LIQUID_FLOW<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  PRESSURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN 1e-3<br/>
&ensp; $KEEP_VALUES<br/>


## Restrictions

**Processtypes:**<br/>
&ensp;HEAT_TRANSPORT<br/>
**Geotypes:**<br/>
&ensp;POLYLINE<br/>
**Configurations:**<br/>
&ensp;OGS_FEM<br/>&ensp;OGS_FEM_SP<br/>&ensp;OGS_FEM_MKL<br/> &ensp;OGS_FEM_MPI<br/>

