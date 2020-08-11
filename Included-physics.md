_FIXME: This page is not yet updated for NCrystal release v2.0.0 (see [[Announcement-Release2.0.0]] for details!!) and also does not mention the LCBragg model for layered crystals like pyrolythic graphite_

## Bragg diffraction 

NCrystal treats the valid Bragg diffractions on each reflection planes explicitly. The [SCBragg](https://github.com/mctools/ncrystal/blob/master/ncrystal_core/include/NCrystal/NCSCBragg.hh) component simulates the Bragg diffraction process in mosaic single crystals, of which the crystallite orientations and the d-spacing deviations can be described by Gaussians. This component is formulated to be valid even in the extreme case where the mosaicity is much larger than the take-off angle, so it is capable of simulating back-scattering geometries. It has been thoroughly tested against the solution of the Darwin equation [1]. The [PCBragg](https://github.com/mctools/ncrystal/blob/master/ncrystal_core/include/NCrystal/NCPCBragg.hh) component can be used to simulate ideal poly-crystals or loosely packed powders, where the crystallite distribution is isotropic.

## Inelastic scattering 

The [SimpleBkgd](https://github.com/mctools/ncrystal/blob/master/ncrystal_core/include/NCrystal/NCSimpleBkgd.hh) component calculates the sum of the total inelastic and the incoherent elastic cross sections. The employed theoretical approximations include harmonic approximation [2], incoherent approximation [3] and Debye approximation [4]. The parameters for the inelastic scattering cross section in a lattice are effectively reduced to the Debye temperature and material temperature. Based on this component, a methodology has been developed to extrapolate the total scattering cross section from solely the experimental atomic mean square displacements at a finite temperature. The sensitivity of this methodology to the experimental and numerical uncertainties has not been systematically studied. However, this methodology shows very promising performance (see [[Data library|Data-library]]). Implied by the employed incoherent approximation and Debye approximation, the small structures in the scattered energy and momentum distributions can not be reproduced by this component. To simplify its numerical implementation, the scattered angle is always sampled isotropically and an option is available to choose either not to change the scattered neutron energy at all, or instead to sample it from a temperature dependent Maxwellian (the default).

## The next major release

The physics in the next major release of NCrystal focus on the detailed treatment for the inelastic scattering and the lifting of a few approximations. The scattering is expected to be sampled directly from the scattering kernels generated either computationally or experimentally, which will not only improve the description of cross-sections, but also introduce proper scattering angles and energy transfer for inelastic components.

### NCrystal supported file formats
In addition to the native .ncmat format, NCrystal currently supports the .nxs, .lau and .laz formats via an optional component.

[1] V.F. Sears, Acta Cryst., A53, 35-45, 1997. <br />
[2] A. Maradudin and A. Fein, Phys. Rev., vol. 128, 2589–2608, 1962. <br />
[3] A. Sjölander, Ark. Fys., vol. 14, 315–371, 1958. <br />
[4] V.F. Sears, Acta Cryst., A47, 441-446, 1991. <br />
