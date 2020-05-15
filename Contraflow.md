# Concept

[Contaflow](https://github.com/drjod/contraflow) is a numerical model to simulate the fluid temperature in thermally non-isolated heat pipes which are laid side by side or are coaxial.
Heat is transported through the pipes by convection and diffuses between the pipes themselves and between the pipes the surrounding. 
The underlying [analytical approach](https://github.com/drjod/jupyter/blob/master/eskilson_steady.ipynb) is static, fast, and it is reliable if load profiles are stable for at least a few hours.
Contraflow is coupled to ogs_kb1 ith first-order source / sink terms, which rely on the concept of thermal resistances between the pipes and the soil and between the pipes themselves. 

Use cases are heat networks and borehole heat exchanger (BHE, e.g. U, 2U). They can be a composition of segments with a distinct embedding (e.g. the diameter and thermal conductivity of the grout in the case of a BHE) and discretization.


![bitmap](https://user-images.githubusercontent.com/12182426/79568830-dd189380-80b6-11ea-9f11-5dc159260335.png)

# USE


Contraflow is activated with a source-term instance. As an example, the ST-File in the test case [eskilson](https://github.com/drjod/ogs_kb1_testCases/tree/master/BHE/eskilson/LIQUID_FLOW/pris) reads:

```
#SOURCE_TERM
 $PCS_TYPE
  HEAT_TRANSPORT
 $PRIMARY_VARIABLE
  TEMPERATURE1
 $GEO_TYPE
  POINT P_BHE
 $CONTRAFLOW_PIPES
  1 .0262 .032 .0262 .032 .059397 .38 .38 ; (0: U, 1: 2U) d_0_i d_0_o d_1_i d_1_o w lambda_0 lambda_1
 .65 5.2e-4 4130 1000 ; fluid: lambda, mu, c, rho
  1  ; number of segments
  55 55. 0.12 2.3  ; ground number_of_elements length diameter lambda_g
 $CONTRAFLOW_INPUT
  1  ; number_of_data_sets (steps)
  1e10 0 4.43e-4 50 ; time forcing_option Q [m3/s] T_in  
 $DIS_TYPE
  CONSTANT_NEUMANN 1.
```

Care must be taken that the discretization in Contraflow is consistent with the numerical mesh of the HEAT_TRANSPORT process:
 
1. The point P_BHE (in GLI-File) is the location of the BHE head (figure above) and must match with a mesh node.
2. The number of elements in a segment must be selected accordingly such that nodes on both meshes match.
3. The extent of the BHE must be considered when creating the mesh of the HEAT_TRANSPORT process.

Two options exist for the temperature forcing, e.g. at the BHE head:
1. The inlet temperature is given, e.g. with the source term above a 2U-BHE is permanently loaded with 50°C.
2. The temperature spread between an inlet and outlet pipe is given (see test case [eskilson_DT](https://github.com/drjod/ogs_kb1_testCases/tree/master/BHE/eskilson_DT/LIQUID_FLOW/pris)).

# Examples

&nbsp;&nbsp;[eskilson](https://github.com/drjod/ogs_kb1_testCases/tree/master/BHE/eskilson/LIQUID_FLOW/pris)
&nbsp;&nbsp;[eskilson_DT](https://github.com/drjod/ogs_kb1_testCases/tree/master/BHE/eskilson_DT/LIQUID_FLOW/pris)

# Restrictions

Processtypes:

  HEAT_TRANSPORT

Geotypes:

  POINT (no connections between BHEs yet)

Configurations:

  OGS_FEM

  OGS_FEM_SP

  OGS_FEM_MKL