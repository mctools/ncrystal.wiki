TODO

Mention NC1 components + brief note about NC2 plans.

NCrystal 1 treats the valid Bragg diffractions on each reflection planes explicitly. The SCBragg component simulates the Bragg diffraction process in mosaic single crystals, of which the crystallite orientations and the d-spacing deviations can be described by Gaussians. This component is formulated to be valid even in the extreme case where the mosaicity is much larger than the take-off angle, so it is capable of simulating back-scattering geometry. The PCBragg component can be used to simulate ideal poly-crystals or loosely packed powers, where the crystallite distribution is isotropic.

The PhononDebye component calculates the sum of the total inelastic and the incoherent elastic cross sections. The employed theoretical approximations include harmonic approximation, incoherent approximation and Debye approximation, which implies the dynamical properties do not evolve at finite temperatures, the loss of coherent structure peaks in the scattered angular distribution, and the loss of energy structure peaks in the scattered energy distribution, respectively.           