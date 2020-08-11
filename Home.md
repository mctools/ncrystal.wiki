**NCrystal : a library for thermal neutron transport in crystals**

NCrystal is a library and associated tools which enables calculations for Monte Carlo simulations of thermal neutrons in crystals, focusing initially on scattering in single-crystals or polycrystalline materials and powders, including both coherent elastic (Bragg) diffraction and various models for inelastic scattering on phonons. Written in C++, interfaces and infrastructure facilitate integration into existing simulation frameworks such as [Geant4](https://geant4.cern.ch/) or [McStas](http://mcstas.org/), as well as allowing direct usage from C++, C or Python code or via command-line tools. While the C++ library is designed with a high degree of flexibility in mind for developers, typical end-user configuration is deliberately kept simple and uniform across various applications and APIs - this for instance allows tuning and validation of a particular crystal setup to be performed in one tool before it is then deployed in another.

NCrystal comes with a set of validated data files, including many crystals important at neutron scattering facilities. For more information, visit the [[data library|Data-library]].

Supporting compilation with all C++ standards, the code has no third-party dependencies and is available under a highly liberal open source license (Apache 2.0).<sup>[1](#footnote1)</sup> It was developed in close collaboration by Xiao Xiao Cai (formerly [DTU](http://www.dtu.dk/) and [ESS](https://www.europeanspallationsource.se/), now [CSNS](http://english.ihep.cas.cn/csns/)) and Thomas Kittelmann ([ESS](https://www.europeanspallationsource.se/)) and was supported in part by the European Union’s Horizon 2020 research and innovation programme under grant agreement No 676548 (the BrightnESS project).

More details about the NCrystal library and framework can be found in the detailed publication:

X.-X. Cai and T. Kittelmann, NCrystal: A library for thermal neutron transport, Computer Physics Communications 246 (2020) 106851, https://doi.org/10.1016/j.cpc.2019.07.015

<a name="footnote1" href="#footnote1">[1]</a>: *Some optional components, allowing support for `.nxs`, `.laz` and `.lau` files in addition to the native `.ncmat` files, are available under a different license due to included third party code.*
