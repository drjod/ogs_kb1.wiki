# Concept
Well-Doublet-Control (WDC) is a tool for dynamic storage simulations where 
1. the flow (pumping) rate is calculated and
2. the  thermal state of the storage is evaluated
at run-time.

The tool is an [external code](https://github.com/drjod/WellDoubletControl) that is linked as a static library.

The thermal storage or withdrawal rate is given as as an input parameter. Furthermore, target and extremum values are given. Three algorithms are implemented:


1. The pumping rate Q is an input parameter and WDC evaluates each time-step if the becomes is full or empty when certain amount of heat is stored or withdrawn. The heat storage rate is accordingly adjusted such that the temperature T_HE at the heat exchanger remains between a maximum and minimum value; 
2. A target temperature for the temperature at the heat exchanger T_HE is an input parameter. WDC calculates based on that the pumping rate Q and adjusts the heat rate if the calculated pumping rate exceeds a maximum value. 
3. A temperature spread is an input parameter. WDC evaluates the temperature of the storage fluid at the heat exchanger T_HE and an upstream location T_UP, e.g. the cold well during storage at an ATES. The pumping rate is calculated and evaluated as in modus 2.

| Algorithm | Target     | Extremum |
| ----------|:----------:| --------:|
| 0         | Q          | T_HE     |
| 1         | T_HE       | Q        |
| 2         | T_HE - T_UP| Q        |


# Use

WDC is activated with a  source-term instance (ST-File):
```
#SOURCE_TERM
 $PCS_TYPE
  HEAT_TRANSPORT
 $PRIMARY_VARIABLE
  TEMPERATURE1
 $GEO_TYPE
  POINT P_HE  ; heat source / sink //  heat exchanger
 $WELL_DOUBLET_GEOMETRY
  POINT P_AT_WW ; warm well 1 // measurement point
  POLYLINE PLY_WW_ST_LIQUID   ; warm well 1 // liquid flow BC
  POINT P_AT_CW   ; cold well 2 // measurement point
  POLYLINE PLY_CW_ST_LIQUID   ; cold well 2 // liquid flow bc
 $DIS_TYPE
  CONSTANT 1
 $WELL_DOUBLET_PARAMETER
  6 1 0.1 10 1e-5 ; number_of_entries well_shutdown_temperature_range accuracy_temperature accuracy_powerrate accuracy_flowrate
1728000         1       2e6     70      0.01  ; time algorithm_id power_target target extremum - until 1728000 (including) - 20 days
2590000         1       5e6     70      0.01 ; after 1728000 until 2590000 (30 days)
3456000         1       1e3     70      0.01 ; after 2590000 until 3456000 (40 days)
4320000         1       -1e6    13      -0.01 ; after 2590000 until 3456000 (40 days)
5184000         1       -5e6    13      -0.01 ; after 3456000
1e20            1       -1e2    13      -0.01 ; after 3456000
#STOP

```

WDC requires a coupling loop (Num-File):
```
$OVERALL_COUPLING
 5 25

#NUMERICS
 $PCS_TYPE
  LIQUID_FLOW
 $ELE_MASS_LUMPING
  1
 $LINEAR_SOLVER
; method norm error_tolerance max_iterations theta precond storage
  2 6 1.e-14 50000 1 1 2
 $ELE_GAUSS_POINTS
  2
 $COUPLING_CONTROL
  LMAX .1

#NUMERICS
 $PCS_TYPE
  HEAT_TRANSPORT
 $LINEAR_SOLVER
; method norm error_tolerance max_iterations theta precond storage
  2 6 1.e-14 50000 1.0 1 2
 $ELE_GAUSS_POINTS
  2
 $COUPLING_CONTROL
  LMAX .1
#STOP
```

# Example

Results of the test case axismmetric_circuit_1 with the source term above (algorithm 1):

![wdc_total](https://user-images.githubusercontent.com/12182426/79494342-23bcae00-8023-11ea-8cd7-dac4ab2f2f2e.png)

**Processtypes:**

HEAT_TRANSPORT with LIQUID_FLOW

**Geotypes:**

POINT

**Configurations:**

OGS_FEM, OGS_FEM_SP, OGS_FEM_MKL


**Examples:**

In folder wellDoubletControl:
aquifer_1D_0
aquifer_1D_1
aquifer_cylindric_1
axismmetric_circuit_0
axismmetric_circuit_1
axismmetric_circuit_2