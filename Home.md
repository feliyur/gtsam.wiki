## Conventions

### Pose3: 
By default, representation order is yaw-pitch-roll-x-y-z, such is also the order in covariance matrix / marginals. 

### Rot3: 
Constructed from angles Ypr, rotations are applied in inverse, i.e. 

$$ R(\psi=Yaw, \theta=Pitch, \phi=Roll) \doteq R_\psi\cdot R_\theta\cdot R_\phi $$