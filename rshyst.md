# Model Classes

## HysteresisModel

## JilesAtherton
***A Jiles-Atherton magnetic hysteresis model***

`JilesAtherton(alpha, a, Ms, k, c, wa=0, Ka=0, theta=0, phi=0, sat_tol=1e-3, integrator="RK4", units="SI")`

**Args**:

  * `alpha`: Domain coupling strength
  * `a`: Domain wall density (A/m or T)
  * `Ms`: Saturation magnetization of material (A/m or T)
  * `k`: Pinning site breaking energy (A/m or T)
  * `c`: Magnetization reversability
  * `dH`: Magnetizing field step-size ()
  * `wa`: Relative weight of anisotropic effects (default 0.)
  * `Ka`: Average anisotropy energy density (J/m^3, default 0)
  * `theta`: Easy axis polar angle (radians, default 0)
  * `phi`: Easy axis azimuthal angle (radians, default 0)
  * `sat_tol`: Largest relative change in magnetization at saturation (default 1e-3)
  * `integrator`: Integrator used for solving differential equation (default 'RK4')
  * `units`: (default "SI")

The ```integrator``` argument must be one of: ```EULER``` (simple Euler); ```RK4``` (4th order Runge-Kutta); or ```RK45``` (4th/5th order Runge-Kutta).

Parameters can be set to obtain models for both isotropic and anisotropic materials. If the parameters for either the relative anisotropy contribution (```wa```) or the average anisotropy energy density (```Ka```) are not set or are set to 0, an isotropic model will be used.

## 