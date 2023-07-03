Fluid and heat exchange between a well and the surrounding subsurface is calculated in a regional underground model with three source / sink terms.

![Screenshot from 2023-07-03 17-04-48](https://github.com/drjod/ogs_kb1/assets/12182426/b77dac73-96d2-4c87-ad12-5c1b8011a232)

# 1. Peaceman (diffusive) fluid exchange flux
## Concept
The Peaceman approach is used to calculate the fluid exchange between a well and an aquifer. The pressure beyond the well radius has a logarithmic profile while the pressure at the well node depends on the discretization, which has a minimum grid length. The simulator calculates the source / sink  term with an equivalent radius (example values for prisms, hexaedra below) for a correction term according to:  
![Screenshot from 2023-07-03 15-30-37](https://github.com/drjod/ogs_kb1/assets/12182426/91f81a3f-fa23-473e-a24d-ec6ea056a75d)

## USE

The exchange flux calculation is selected with the keyword $BOREHOLE in a #SOURCE_TERM for the LIQUID_FLOW process. Select mode 0 for the Peaceman flux and provide the (outer) well radius. The pressure in the borehole can either be given (keyword $BOREHOLE_GIVEN_VALUE) or it comes from connected nodes on line elements (keyword $CONNECTED_NODES).

Examples are given by (test case well/peaceman_liquid):

#SOURCE_TERM<br/>
&ensp;  $PCS_TYPE<br/>
&emsp;   LIQUID_FLOW<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  PRESSURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE WELL<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN 1<br/>
&ensp; $BOREHOLE<br/>
&emsp;  0 .1  1 ; mode 0 (diffusive / conductive): peaceman radius_e, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>
&emsp; ; to use with $BOREHOLE_GIVEN_VALUE or with $CONNECTED_GEOMETRY<br/>
&ensp; $BOREHOLE_GIVEN_VALUE<br/>
&emsp; 1e6<br/>

and (test case well/peaceman_liquid_connected):

#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  LIQUID_FLOW<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  PRESSURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE AQUIFER_WARM<br/>
&ensp; $CONNECTED_GEOMETRY<br/>
&emsp;  POLYLINE BOREHOLE_AQUIFER_WARM<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN 1<br/>
&ensp; $BOREHOLE<br/>
&emsp;  0 .1  1 ; mode 0 (diffusive / conductive): peaceman radius_e, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>



# 2. Peaceman (conductive) heat exchange flux
## Concept
The Peaceman source / sink term is used in a similar manner as above (1.) in order to calculate conductive heat exchange through well casings:
![Screenshot from 2023-07-03 15-30-58](https://github.com/drjod/ogs_kb1/assets/12182426/6d50019a-6405-4b03-8929-376992a575b6)

## USE

The exchange flux calculation is selected with the keyword $BOREHOLE in a #SOURCE_TERM for the HEAT_TRANSPORT process. Select mode 0 and provide the well (outer) radius. The temperature can either be given or it comes from connected nodes from line elements (see "1. Peaceman (diffusive) fluid exchange flux").

An exampe is given by (test cases well/peaceman_heat_pris, well/peaceman_heat_hex):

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
&emsp;  0 .1  1 ; mode 0 (conductive): peaceman radius_e, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>
&ensp; $BOREHOLE_GIVEN_VALUE<br/>
&emsp;  343.15 ; primary variable or with $CONNECTED_GEOMETRY<br/>

# 3. Advective heat exchange flux
## Concept
Advective heat transport is calculated according to:
![Screenshot from 2023-07-03 15-31-06](https://github.com/drjod/ogs_kb1/assets/12182426/dd6882a7-7605-451f-b2d8-e4ab85ae64cc)

## USE
The advective exchange flux calculation is selected with the keyword $BOREHOLE in a #SOURCE_TERM for the HEAT_TRANSPORT process and the mode 1. The temperature in the borehole can either be given (keyword $BOREHOLE_GIVEN_VALUE) or it comes from connected nodes on line elements (keyword $CONNECTED_NODES). Take care that the $KEEP_VALUES keyword is used when the fluid flux is set for the LIQUID_FLOW process such that is is available for the HEAT_TRANSPORT process.

Example source terms with a given borehole temperature reads (test case well/advective_heat_exchange):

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
&emsp;  1  1 ; mode 0 (diffusive/ conductive): peaceman radius_e, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>
&emsp;           ; to use with $BOREHOLE_GIVEN_VALUE or with $CONNECTED_GEOMETRY; mode 1 (advective): verbosity<br/>
&ensp; $BOREHOLE_GIVEN_VALUE<br/>
&emsp;  20.<br/>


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

Example source terms with connected line elements and with a fluid flux from the peaceman approach (1. above) read (test case well/advective_heat_exchange_connected):




#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  HEAT_TRANSPORT<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  TEMPERATURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE AQUIFER_WARM<br/>
&ensp; $CONNECTED_GEOMETRY<br/>
&emsp;  POLYLINE BOREHOLE_AQUIFER_WARM<br/>
&ensp; $DIS_TYPE_CONDITION<br/>
&emsp; CONSTANT_NEUMANN 1<br/>
&emsp;  PCS LIQUID_FLOW<br/>
&emsp;  PRESSURE1<br/>
&emsp;  0. 0. 0. 0.<br/>
&ensp; $BOREHOLE<br/>
&emsp;  1   1 ; mode 0 (diffusive / conductive): peaceman radius_e, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>


#SOURCE_TERM<br/>
&ensp; $PCS_TYPE<br/>
&emsp;  LIQUID_FLOW<br/>
&ensp; $PRIMARY_VARIABLE<br/>
&emsp;  PRESSURE1<br/>
&ensp; $GEO_TYPE<br/>
&emsp;  POLYLINE AQUIFER_WARM<br/>
&ensp; $CONNECTED_GEOMETRY<br/>
&emsp;  POLYLINE BOREHOLE_AQUIFER_WARM<br/>
&ensp; $DIS_TYPE<br/>
&emsp;  CONSTANT_NEUMANN 1<br/>
&ensp; $BOREHOLE<br/>
&emsp; 0 .1  1 ; mode 0 (diffusive / conductive): peaceman radius_e, verbosity (0, 1 or 2)<br/>
&emsp;          ; mode 1 (advective): verbosity<br/>

