## Determination based on mass balance between initial and final state (Equation 5.4.6 from [1])

```math
R_{preform, outside}^{3}(\phi) - R_{preform, inside}^{3}(\phi) = R_{cavity}^{3}(\phi) - R_{part, inside}^{3} (\phi)
```
* Applicable to a blowing process that is (mostly) spherically biaxial (i.e. preform moves both 'down' and 'out"
* Target article and preform must have rotational symmetry around the vertical axis -hence suitable for bottles (blow moulding) and cups (thermoforming), not for suitcases..
* Results only really make sense if coordinate origin sits on the axis of rotational symmetry (duh) and equidistant-ish from points making up final article
* $\phi$ is the angle between 
   * the line connecting the coordinate origin to the segment currently under consideration
   * and the vertical axis
* Each segment of mass has one $\phi$ and vice versa. Mass is not transferred to other segments, merely distributed differenly in a segment (initially: thick-walled segment of small radius, finally: thin-walled segment of big radius - image a walnut being blow up like a rubber balloon)
* Wall thickness of target article and preform are calculated from the differences in radii


## Descriptive formula w.r.t to time and viscosity (Equation 5.4.26 from [1])
```math
v(\phi)=C \left ( 1- \frac{3cos^{2}(\phi)-1} {3cos^{2}(\phi_{cnt})-1} \right )
```
Further transformation can be made when using/assuming that:
* The 'global variable' contact angle $\phi_{cnt}$ is 90° (For the segment at an angle of 90°, contact to the wall is assumed)
* The 'local per-segment variable' $\phi$ is small (segment is far away from part of the preform already touching the wall)
* $v(\phi)={u(\phi, R)} \cdot {R^{2}}$ (eq. 5.4.8)
* $u(\phi,R) = \frac{dR}{dt}$ (eq. 5.4.1)
  
which then yields

```math
\frac{dR}{dt} = 3\frac{C}{R^{2}}
```
The presence of R² in the divisor means that large radii grow more slowly, causing smaller radii to 'catch up' and shrink the wall thickness.

## What's C?

C describes relation between blowing pressure applied and preform viscosity for any segment. High pressures or low viscosites raise C and vice versa. 

To more realistically model thermoplastic materials, two factors must be described:
* Softening with higher strain (hyperelastic behaviour)
* Hardening with higher strain rates (viscoelastic behaviour)

In practical terms, this might mean:
* Evaluate the thickness (= radius difference on this angle). On account of volume/mass conservation, thinner segments have been subjected to more biaxial stretch. A suitable function should now raise C as thickness decreases.
* Also evaluate the evolution of the thickness in time. Another suitable function should then lower C proprotional to the strain rate (which for our purpose is directly linked to the rate at which the thickness shrinks).

## Contact angle stuff
In simple terms, the big 'cosine term' on the left causes velocity to decrease in proximity to the contact angle.

Once the outer radius of a segment reaches the mould cavity, the 'global variable' contact angle $\phi_{cnt}$ must be updated. The angle of the touching segment becomes the new contact angle.

## Generalisation of mass balance to non-spherical flows (not relevant for IKV)
* We ought to set up a simple potential flow problem (using the boundary element method, perhaps) with the preform as the inlet and the mould cavity as the outlet.
* Flow should be incompressible, laminar and steady-state and driven by a fixed volumetric input stream.
* Along the flow lines generated, we track a passive scalar representing wall thickness
* Where flow lines "spread" out (which is equivalent to decreases in flow speed on account of mass/volume conservation and can thus be detected by negative rates of elongation), the scalar is decremented.


## Literature
[1] Groot, J.: Numerical shape optimisation in blow moulding, Technische Universiteit Eindhoven, 2011 — DOI: 10.6100/IR709254

[2] Groot, J. a. W. M. ; Giannopapa, C. G. ; Mattheij, R. M. M.: Numerical Optimisation of Blowing Glass Parison Shapes. American Society of Mechanical Engineers Digital Collection, 2010, p. 637–646 - DOI: 10.1115/PVP2009-77946
