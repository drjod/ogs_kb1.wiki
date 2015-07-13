###SourceTerm subkeywords for NNNC:<br>
```python
#SOURCE_TERM 
 $PROCESS 
  HEAT_TRANSPORT$GEO_TYPE
  SURFACE  surf_to   ; downwind surface ("to") 
 $DIS_TYPE
  CONSTANT_NEUMANN   1.0 ; required for NNNC 
 $CONNECTED_GEOMETRY <br>
  SURFACE surf_from  ; upwind surface ("from")
 $CONNECT_PARAMETERS 
  alpha    verbosity       ; exchange coefficient   verbosity level = 0, 1 
 $CONNECT_MODE 
;  0    ;  symmetric mode, addition at to-surface, substraction at from-surface (diffusion dominated)
;  1  nicht symm   ; non-symmetric: only addition at to-surface (advection dominated) 
;  2  ref_element_number   n_ref_x, n_ref_y, n_ref_z minimum_velocity_abs 
 ; v is velocity at reference element 
 ; if abs(v) > min_vel and if (v*n_ref) > 0: non-symmetric in direction of n_ref 
 ; if abs(v) > min_vel and if (v*n_ref) < 0: non-symmetric in direction of -n_ref 
 ; if abs(v) < min_vel:  symmetric 
```