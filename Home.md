## (Default) Conventions

### Pose3: 
By default, representation order is yaw-pitch-roll-x-y-z, such is also the order in covariance matrix / marginals. 

for pose transformations: 

<dl>
  <dt>translation</dt>
  <dd>Location of pose (p) in global(g), <img src="https://latex.codecogs.com/svg.latex?t_{g\to&space;p}^g" /> 

  <dt>rotation</dt>
  <dd>Rotation from pose to global, <img src="https://latex.codecogs.com/svg.latex?R_p^g" /> </dd>
</dl>



### Rot3: 
Constructed from angles Ypr, rotations are applied in inverse, i.e. 

<img src="https://latex.codecogs.com/svg.latex?R(\psi=Yaw,\theta=Pitch,\phi=Roll)&space;\doteq&space;R_\psi\cdot&space;R_\theta\cdot&space;R_\phi" />

<!---
[//]: # $$ R(\psi=Yaw, \theta=Pitch, \phi=Roll) \doteq R_\psi\cdot R_\theta\cdot R_\phi $$
-->

## Notes

#### Auto-grad
Seems that auto-diff. w.r.t. pose uses (Lie algebra) approximation that is only correct around 0 (unit rotation at origin). Need to check. 

#### Factor hierarchy
NonlinearFactor --> NoiseModelFactor --> etc. 

##### NonlinearFactor 
Requires linearize()

##### NoiseModelFactor
Requires whitenedError