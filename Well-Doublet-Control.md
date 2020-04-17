# Concept
Well-Doublet-Control (WDC) is a tool for dynamic storage simulations (ATES, BTES) where 
1. the flow (pumping) rate is calculated and
2. the  thermal state of the storage is evaluated

for each time step at run-time based on the time series of the thermal exchange (storage or withdrawal) rate and further constraints, which are target and threshold values for temperature and pumping rate.

The tool is an [external code](https://github.com/drjod/WellDoubletControl) that is linked as a static library to [ogs_kb1](https://github.com/drjod/ogs_kb1).

Three algorithms exist:


1. The pumping rate Q is an input parameter and WDC evaluates each time-step if the thermal demand (storage or withdrawal) can be satisfied. The heat storage or withdrawal is accordingly adjusted such that the temperature T_HE at an interface (often a heat exchanger) between the storage and a technical system remains between a minimum and maximum value. 
2. A target temperature for the temperature at the interface T_HE is an input parameter. WDC calculates the pumping rate Q and adjusts the heat storage or withdrawal rate if the calculated pumping rate exceeds a maximum value. 
3. A target temperature spread is an input parameter. WDC evaluates the temperature of the fluid at the interface T_HE and an upstream location T_UP, e.g. the cold well during storage at an ATES. The pumping rate is calculated as in algorithm 2 and the thermal exchange is adjusted if necessary.

Summing up, the algorithms operate the storage on the basis of different input parameter sets. These consist besides the heat exchange (storage or withdrawal) rate of:


| Algorithm | Target                         | Threshold extremum         |
| ----------|:------------------------------:| --------------------------:|
| 0         | Pumping rate Q                 | Interface temperature T_HE |
| 1         | Interface temperature T_HE     | Pumping rate Q             |
| 2         | Temperature spread T_HE - T_UP | Pumping rate Q             |

WDC operates the storage as much as possible in a way that a target is met (result = target value) while a threshold rule is met as well.
For instance, when storing with algorithm 1, the interface temperature T_HE should match a target value while the pumping rate Q does not exceed a maximum value. 

# Use

WDC is activated with a source-term instance (ST-File of the test case [axisymmetric_circuit_1](https://github.com/drjod/ogs_kb1_testCases/tree/master/wellDoubletControl/axisymmetric_circuit_1/LIQUID_FLOW/quad) for algorithm 1):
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
The source-term-specification for the other two algorithms is similar (see folder [axisymmetric_circuit_0](https://github.com/drjod/ogs_kb1_testCases/tree/master/wellDoubletControl/axisymmetric_circuit_0/LIQUID_FLOW/quad) for algorithm 0 and [axisymmetric_circuit_2](https://github.com/drjod/ogs_kb1_testCases/tree/master/wellDoubletControl/axisymmetric_circuit_2/LIQUID_FLOW/quad) for algorithm 2).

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

Results of the test case [axisymmetric_circuit_1](https://github.com/drjod/ogs_kb1_testCases/tree/master/wellDoubletControl/axisymmetric_circuit_1/LIQUID_FLOW/quad) with the source term above (algorithm 1):

![wdc_inked](https://user-images.githubusercontent.com/12182426/79496362-51efbd00-8026-11ea-928a-6dfb2e42b768.png)

The following six phases are illustrated (resulting power rate in yellow):
1. Regular heat storage
2. Excess storage demand
3. Storage deficit
4. Regular heat withdrawal
5. Excess withdrawal
6. Withdrawal deficit

A flag shows the state of the storage:

0. Excess demand (thermal storage or withdrawal)
1. Regular operation
2. Deficit demand

Deficit demand is a particular state that can occur when the algorithms 1 and 2 are used: The target temperature (spread) cannot be reached and the storage is operated with a minimum pumping rate. 

**Available examples:**

in folder [wellDoubletControl](https://github.com/drjod/ogs_kb1_testCases/tree/master/wellDoubletControl)

&nbsp;&nbsp;aquifer_1D_0

&nbsp;&nbsp;aquifer_1D_1

&nbsp;&nbsp;axismmetric_circuit_0

&nbsp;&nbsp;axismmetric_circuit_1

&nbsp;&nbsp;axismmetric_circuit_2

# Restrictions

**Processtypes:**

&nbsp;&nbsp;HEAT_TRANSPORT with LIQUID_FLOW

**Geotypes (for the interface, e.g. heat exchanger):**

&nbsp;&nbsp;POINT

**Configurations:**

&nbsp;&nbsp;OGS_FEM

&nbsp;&nbsp;OGS_FEM_SP

&nbsp;&nbsp;OGS_FEM_MKL

