

## Concept
Flow in wells (pipes) is calculated with the Darcy-Weisbach friction formula:
![Screenshot from 2023-07-06 15-52-30](https://github.com/drjod/ogs_kb1/assets/12182426/caff3de9-8cde-42a6-905e-6864bad70e71)

## Use

Select DARCY_WEISBACH in the #MATERIAL_PROPERTY with the keyword $PERMEABILITY_TENSOR. The friction factor can be set as a constant or the Blasius and Pethukhov relationships can be used. An example is given by (test cases well/pipeflow_x, well/pipeflow_z):

#MEDIUM_PROPERTIES<br/>
&ensp;   $GEOMETRY_DIMENSION<br/>
&emsp;    1<br/>
&ensp;   $GEOMETRY_AREA<br/>
&emsp;    .031<br/>
&ensp;   $POROSITY<br/>
&emsp;    1 1.<br/>
&ensp;   $TORTUOSITY<br/>
&emsp;    1 1.0<br/>
&ensp;   $STORAGE<br/>
&emsp;    1 1e-5<br/>
&ensp;   $PERMEABILITY_TENSOR<br/>
&emsp;     DARCY_WEISBACH<br/>
&emsp;     CONSTANT 7.57e-5 .1<br/>
&emsp;          ; CONSTANT friction_coefficient pipe_diameter<br/>
&emsp;          ; BLASIUS pipe_diameter<br/>
&emsp;          ; PETUKHOV pipe_diameter<br/>

The density can depend on the temperature. By default, the element average values are taken. As an alternative, the temperature value from a specific mesh node can be selected with the keyword 

$DARCY_WEISBACH_DENSITY_NODE_NUMBER<br/>
 0 ; mesh node number

(see test case well/pipeflow_z)
