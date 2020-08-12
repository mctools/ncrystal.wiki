
At its core, the NCrystal is a standalone library which based on
user-configuration choices and appropriate crystallographic [[data files|Data-library]]
(see below), can provide information and simulations relevant
to thermal neutron transport through crystals. For instance, this means that
NCrystal provides interaction cross sections as well as the capability to
generate randomised scatterings, for example in the form of appropriately
selected energy transfers or scattering angles/output directions.

Intended to be as highly embeddable and widely useful as possible, NCrystal
facilitates a variety of interfaces, so users might access its capabilities
using whatever tool or interface is most suited for their needs:

* From C, C++ or Python code (see examples: [C](https://github.com/mctools/ncrystal/blob/master/examples/ncrystal_example_c.c), [C++](https://github.com/mctools/ncrystal/blob/master/examples/ncrystal_example_cpp.cc), [Python](https://github.com/mctools/ncrystal/blob/master/examples/ncrystal_example_py)).
* From the command-line using the `ncrystal_inspectfile` command. Run
  `ncrystal_inspectfile --help for more instructions.
* From a simulation tool which already has NCrystal interfaces. Currently this
  means [Geant4](https://geant4.cern.ch/) ([see example](https://github.com/mctools/ncrystal/blob/master/examples/ncrystal_example_g4sim.cc)) and [McStas](http://mcstas.org/) (see
  instructions in [README](https://github.com/mctools/ncrystal/blob/master/README) file).

A very important feature is that NCrystal provides a uniform string-based
configuration syntax (see below), shared by all of the above interfaces. That
means that it is possible to investigate a material configuration from within
any of the above options, before then proceeding to use it in another. For
instance, it is possible to use standard NCrystal command line tools to quickly
inspect and tune a material configuration before using the resulting material in
a more complicated setup (perhaps inside Geant4 or McStas). Or, one might
investigate a setup interactively with Python

# Setting up

Assuming you (or someone else) have already [[installed NCrystal|Get-NCrystal]], you should source the `setup.sh` script found among the installed files in order to use it (you might put a line like `. /somewhere/myncrystal/setup.sh` in your `.bashrc` file to have this done always. You can then run the following command in order to verify the validity of your installation:

 ```ncrystal_inspectfile --test```

For something a bit more visual, you can also try to run `ncrystal_inspectfile
Al_sg225.ncmat` to visualise cross-sections and scatterings of
polycrystalline aluminium.

# Uniform material configuration syntax

An NCrystal configuration string specifying a given crystalline material, usually has the form:

```C
"<DataFileName>;opt1=val1;opt2=val2;...;optn=valn"
```

First and foremost one must provide the name of a crystallographic data-file in a supported format (always .ncmat, optionally also .nxs, .laz or .lau), which contains basic crystalline information about the crystal structure - either as basic unit cell parameters (lattice dimensions and angles, contained atoms, etc.) or possibly more extensive derived data structures (like HKL lists with precalculated structure factors or even 2D scattering kernels for, etc.). After that comes a list of options pertaining to the particular configuration in which the crystal structure is to be used. This could for instance be the material temperature, packing factor (for polycrystalline powders), orientation and mosaicity (for single crystals).

To pick a data file, most users will probably want to start by visiting the NCrystal [[data library|Data-library]], which contains a large number of data files written and validated by the NCrystal developers, and includes plots and printouts of relevant information, validation against experimental data, etc. Once a file has been chosen, it can either be downloaded, or (given that the file might already be included with your NCrystal installation), just its name noted.

(NB: It is of course also possible for advanced users to set up materials in C++ using a traditional Object-Oriented interface, but that is beyond the scope of this short introduction).

## Examples of configuration strings

Here are some examples of configuration strings and their results:

* `"Al_sg225.ncmat"`

    Polycrystalline aluminium at default temperature of room temperature (20C=293.15K), with a (hopefully) sensible tradeoff between precision and CPU/memory requirements. The file `Al_sg225.ncmat` will be found if it resides in the current working directory, if it is in a directory pointed at with the environment variable `NCRYSTAL_DATADIR`, or if it was installed with NCrystal (like files from the [[data library|Data-library]] are by default).

* `"/some/path/Al_sg225.ncmat"`

    Same, but specifying the file location via an absolute path.

* `"Al_sg225.ncmat;temp=-100C"`, `"Al_sg225.ncmat;temp=173.15K"`, `"Al_sg225.ncmat;temp=173.15"`

    Also polycrystalline aluminium, but now with a temperature of -100C=173.15K, here specified in three different ways (note that the default unit is kelvin).

* `"Ni_sg225.ncmat;temp=50C,packfact=0.5"`

    Loosely (50%) packed powdered nickel at 50C.

* `"Ge_sg227.ncmat;mos=20.0arcmin;dir1=@crys_hkl:5,1,1@lab:0,0,1;dir2=@crys_hkl:0,-1,1@lab:0,1,0"`

   Single crystalline mosaic Germanium, which might be used in monochromators or analysers in a neutron instrument. The configuration of single crystals necessarily gets slightly more complicated, due to the need to specify the orientation of the crystal. This is done here by specifying that the normal of the (h,k,l)=(5,1,1) plane should point along the z-axis in the laboratory system, and the normal of the (h,k,l)=(0,-1,1) plane should point along the y-axis. By default, it results in an error if the angle between the specified directions in the crystal frame and the specified laboratory frame are not essentially identical. For simplicity, it is possible to increase this tolerance, when one is only interested in exact alignment of the primary direction (e.g. when one is only concerned with the primary reflection plane of a monochromator): specifying `dirtol=180deg` will relax the condition on the secondary direction maximally.

* `"Al2O3_sg167_Corundum.ncmat;bragg=0"`

    With a slight theoretical cost of realism, the `bragg` parameter set to `0` or `false` can be used to easily and efficiently simulate single crystalline beam filters, by simply assuming that the crystal is oriented so that the incoming neutrons never fulfil the Bragg condition for any planes - or by assuming the crystal is "perfect" in the sense of it having 0 mosaicity, which amounts to the same result. The result is a material in which only the non-Bragg (i.e. inelastic or incoherent) components of the cross-section play a role.

## Full list of available parameters

The [NCrystal paper](https://doi.org/10.1016/j.cpc.2019.07.015 (released with NCrystal v1.0.0) describes the configuration strings in details, but a few variables were introduced/changed in connection with the NCrystal v2.0.0 release, as discussed briefly on [[Announcement-Release2.0.0]].

The reference documentation, with a full list of available parameters and their meaning, is for now embedded in comments in the C++ header file [NCMatCfg.hh](https://github.com/mctools/ncrystal/blob/master/ncrystal_core/include/NCrystal/NCMatCfg.hh), to which users are referred for more information.

