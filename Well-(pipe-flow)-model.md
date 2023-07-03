

## Concept
Flow in wells (pipes) is calculated with the Darcy-Weisbach friction formula:
![Screenshot from 2023-07-03 19-19-37](https://github.com/drjod/ogs_kb1/assets/12182426/b5045bd0-e88f-419f-9403-7c83b2ad5768)

## Use

Select DARCY_WEISBACH in the #MATERIAL_PROPERTY with the keyword $PERMEABILITY_TENSOR. The friction factor can be set as a constant. The Blasius and Pethukhov relationships are implemented as alternatives. An example is given by (test case well/pipeflow):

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
