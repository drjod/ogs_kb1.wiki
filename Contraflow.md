# Concept

[Contaflow](https://github.com/drjod/contraflow) is a numerical model to simulate the fluid temperature in thermally non-isolated heat pipes which are laid side by side or are coaxial.
Heat is transported through the pipes by convection and diffuses between the pipes themselves and between the pipes the surrounding. 
The underlying [analytical approach](https://github.com/drjod/jupyter/blob/master/eskilson_steady.ipynb) is static, fast, and it is reliable if load profiles are stable for at least a few hours.
Contraflow is coupled to ogs_kb1 ith first-order source / sink terms, which rely on the concept of thermal resistances between the pipes and the soil and between the pipes themselves. 

Use cases are heat networks and borehole heat exchanger (BHE, e.g. U, 2U). They can be a composition of segments with a distinct discretization and embedding (varying diameter and thermal conductivity).


![bitmap](https://user-images.githubusercontent.com/12182426/79568830-dd189380-80b6-11ea-9f11-5dc159260335.png)

# USE


Contraflow is activated with a source-term instance, e.g.:

```
#SOURCE_TERM
 $PCS_TYPE
  HEAT_TRANSPORT
 $PRIMARY_VARIABLE
  TEMPERATURE1
 $GEO_TYPE
  POINT P_BHE
 $CONTRAFLOW_PIPES
 (0: U, 1: 2U) d_0_i d_0_o d_1_i d_1_o w lambda_0 lambda_1
; 2U-Sonde: Numbers 0, 1 for U-pipe 0 und 1
; U-Sonde: Give values for U-pipe twice (same number of parameters and order as with 2U)
  1 .0262 .032 .0262 .032 .059397 .38 .38 ; example for 2U BHE
 .65 5.2e-4 4130 1000 ; fluid: lambda, mu, c, rho
  1  ; number of segments
  55 55. 0.12 2.3  ; segment parameters: number_of_elements, length, diameter, lambda of grout
 $CONTRAFLOW_INPUT
  1  ; number_of_data_sets (steps)
; Time, modus, flow rate (m³/s), temperature condition
; Modus 0: Inlet temperature (T_inlet)
; Modus 1: Temperature spread (DT)
86400   1       1e-4    3  ; Heat extraction with DT = 3K  (for t<= 86400 s)
172800  1       1e-4    -3 ; regeneration DT = 3K (for 86400 s < t <= 172800 s)
259200  0       1e-4    1  ; T_inlet = 1°C
345600  0       1e-4    15 ; T_inlet = 15°C
 $DIS_TYPE
  CONSTANT_NEUMANN 1.
```

Care must be taken that the discretization in Contraflow is consistent with the numerical mesh of the HEAT_TRANSPORT process:
 
1. The point P_BHE (in GLI-File) is the location of the BHE head (figure above) and must match with a mesh node.
2. The number of elements in a segment (discretization) must be selected accordingly such that the nodes of the BHE match with the nodes on the numerical mesh for the HEAT_TRANSPORT process.
3. The numerical discretization of the HEAT_TRANSPORT process depends at the BHE on its diameter [Diersch et Al., 2011 ](https://www.sciencedirect.com/science/article/abs/pii/S0098300410003055).

Two options exist for the temperature forcing at the BHE head:
1. The inlet temperature is given   (Modus 0 in the source term, see test case [eskilson](https://github.com/drjod/ogs_kb1_testCases/tree/master/BHE/eskilson/LIQUID_FLOW/pris)).
2. The temperature spread between an inlet and outlet pipe is given (Modus 1 in the source term, see test case [eskilson_DT](https://github.com/drjod/ogs_kb1_testCases/tree/master/BHE/eskilson_DT/LIQUID_FLOW/pris)).


A time curve for the inflow and outflow temperatures and the heat fluxes between the pipes and the subsurface can be generated with an output instance: 
```
#OUTPUT
 $PCS_TYPE
  HEAT_TRANSPORT
 $DAT_TYPE
  CONTRAFLOW
 $TIM_TYPE
   STEPS 1
```
If multiple BHE-source terms exist, multiple files are generated. Output files for the fluid temperatures along the pipes and the heat fluxes with the subsurface along the pipes can be generated with the following output instance:

```
#OUTPUT
 $PCS_TYPE
  HEAT_TRANSPORT
 $DAT_TYPE
  CONTRAFLOW_POLYLINE
 $TIM_TYPE
   STEPS 1
```

Since contraflow calculates the heat exchange between BHEs and the subsurface by using the subsurface temperature, an iteration loop is needed in the subsurface heat transport model. When using ogs_kb1, the iteration loop is specified in a numerics-instance as
```
#NUMERICS
 $PCS_TYPE
 HEAT_TRANSPORT
 $LINEAR_SOLVER
 ; method error_tolerance max_iterations theta precond storage
  2      1       1.e-10       3000           1.0   100     4
 $NON_LINEAR_ITERATION
;type -- error_method -- max_iterations -- relaxation -- tolerance(s)
  PICARD LMAX 100 0.0 .1
 $ELE_GAUSS_POINTS
  2
```  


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