## Conventions

### Pose3: 
By default, representation order is yaw-pitch-roll-x-y-z, such is also the order in covariance matrix / marginals. 

### Rot3: 
Constructed from angles Ypr, rotations are applied in inverse, i.e. 

<img src="https://latex.codecogs.com/svg.latex?\Large&space;R(\psi=Yaw, \theta=Pitch, \phi=Roll) \doteq R_\psi\cdot R_\theta\cdot R_\phi" title="\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />
$$ R(\psi=Yaw, \theta=Pitch, \phi=Roll) \doteq R_\psi\cdot R_\theta\cdot R_\phi $$