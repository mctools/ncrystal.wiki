## Bragg diffraction 
NCrystal 1 treats the valid Bragg diffractions on each reflection planes explicitly. The SCBragg component simulates the Bragg diffraction process in mosaic single crystals, of which the crystallite orientations and the d-spacing deviations can be described by Gaussians. This component is formulated to be valid even in the extreme case where the mosaicity is much larger than the take-off angle, so it is capable of simulating back-scattering geometry. It has been thoroughly tested against the exact solution of Darwin equation [1].  The PCBragg component can be used to simulate ideal poly-crystals or loosely packed powders, where the crystallite distribution is isotropic.

## Inelastic scattering 

The SimpleBkgd component calculates the sum of the total inelastic and the incoherent elastic cross sections. The employed theoretical approximations include harmonic approximation, incoherent approximation and Debye approximation, which imply the dynamical properties do not evolve at finite temperatures, the loss of coherent structure peaks in the scattered angular distribution, and the loss of energy structure peaks in the scattered energy distribution, respectively. Based on this component, a methodology has been developed to extrapolate the total scattering cross section from solely the experimental atomic mean square displacements at a finite temperature. The sensitivity of this methodology to the experimental and numerical uncertainties has not been systematically studied. However, this methodology is surprisingly effective (see [Data library](../Data-library) ).   

## The next major release

The physics in the next major release of NCrystal focus on the detailed treatment for the inelastic scattering and the lifting of a few approximations. The scattering is expected to be sampled directly from the scattering kernels generated either computationally or experimentally. 



[1] V.F. Sears, Acta Cryst., A53, 35-45, 1997.
