###Concept 
![cnnn_pole](https://cloud.githubusercontent.com/assets/12182426/8679185/6df0122a-2a59-11e5-8a3b-3cebcd1176bf.jpg)

Source / sink *Q* for LIQUID_FLOW (L) and HEAT_TRANSPORT (T) <br> <br>
![form_nnnc](https://cloud.githubusercontent.com/assets/12182426/8679190/764175c2-2a59-11e5-9181-eb9a7a1d7c29.jpg) <br> <br>
If the flow field is diffusion-dominated, an additional HEAT_TRANSPORT sink is assigned to the nodes on upwind surface 2 <br> <br>
![form_nnnc2](https://cloud.githubusercontent.com/assets/12182426/8679193/7aa12fc2-2a59-11e5-8340-f7710579364d.jpg)

###SourceTerm subkeywords 

```python
#SOURCE_TERM 
 $PROCESS 
  HEAT_TRANSPORT
 $GEO_TYPE
  SURFACE  SURF_BOTTOM_1 ; downwind surface ("to") - bottom of left pole in figure below
 $DIS_TYPE
  CONSTANT_NEUMANN   1.0 ; required for NNNC 
 $CONNECTED_GEOMETRY 
  SURFACE SURF_BOTTOM_0 ; upwind surface ("from") - bottom of right pole in figure below
 $CONNECT_PARAMETERS 
  1e6  1       ; exchange coefficient alpha,  verbosity level = 0, 1 
 $CONNECT_MODE 
   2 226 0 0 1 1.e-10
;  0    ;  symmetric mode, addition at to-surface, substraction at from-surface (diffusion dominated)
;  1  nicht symm   ; non-symmetric: only addition at to-surface (advection dominated) 
;  2  ref_element_number   n_ref_x, n_ref_y, n_ref_z minimum_velocity_abs 
 ; v is velocity at reference element - selected on right pole in figure below 
 ; if abs(v) > min_vel and if (v*n_ref) > 0: non-symmetric in direction of n_ref 
 ; if abs(v) > min_vel and if (v*n_ref) < 0: non-symmetric in direction of -n_ref 
 ; if abs(v) < min_vel:  symmetric
```
Three modes are implemented to couple transport processes (LIQUID_FLOW has always mode 0 - symmetric case).
The figure below shows the case of highly advectice flow from the left to the right pole. A HEAT_TRANSPORT source is assigned on the nodes at the bottom of the right pole (non-symmetric case). 
 
![nnnc_u](https://cloud.githubusercontent.com/assets/12182426/8655823/0904b8d6-2994-11e5-839c-88c300574d50.jpg)


###Test cases

NNNC_pole <br>
a) advective (mode 1 for HEAT_TRANSPORT) <br>
b) diffusive (mode 0 for HEAT_TRANSPORT) <br>
NNNC_poles <br>
a) U (mode 2 for HEAT_TRANSPORT) <br>
b) O (mode 1 for HEAT_TRANSPORT) <br>
