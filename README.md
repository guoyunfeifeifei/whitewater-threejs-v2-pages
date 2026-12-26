# Whitewater v2 · Physics-Based Pure Visual Three.js Study

Pure-visual, text-free real-time whitewater simulation built on shallow-water flow physics.

- Specific-energy backwater profile and conjugate-depth hydraulic jumps (air entrainment threshold Fr > 1.5)
- Variable-depth shallow-water wave solver (celerity c = sqrt(gH)) for surge propagation, shoaling, breaking and beach swash/backwash
- Ballistic waterfall nappe with continuity thinning (d = q/v), interface aeration and filament breakup
- Coupled foam/bubble transport with delayed buoyant upwelling from the plunge pool, age-dependent bursting, and multi-scale lacy morphology
- Independent GPU droplet solver with gravity, quadratic air drag and turbulent dispersion; Froude-dependent bow Kelvin wake

Live: https://guoyunfeifeifei.github.io/whitewater-threejs-v2-pages/

![Overview](screenshots/01-overview.png)
![Continuous](screenshots/02-continuous.png)
