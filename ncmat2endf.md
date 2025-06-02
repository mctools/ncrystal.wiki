
*WARNING: This page concerns an upcoming feature for NCrystal 4.2.0 and is under construction*

`ncmat2endf` is a tool to export NCrystal models into the [ENDF-6 format](https://www.nndc.bnl.gov/endfdocs/ENDF-102-2023.pdf), to be processed and used by radiation transport codes that could not NCrystal directly. This tool replaces [NJOY+NCrystal](https://doi.org/10.1016/j.nima.2021.166227). `ncmat2endf` is written in Python, and uses [`endf-parserpy`](https://endf-parserpy.readthedocs.io/) to format and output the ENDF files. This ensures compatibility with the ENDF-6 format. Processing of the ENDF files to be used in radiation transport calculations can be done with [`NJOY`](https://github.com/njoy/NJOY2016) or other processing tools.

`ncmat2endf` can be called from the command line interface using the `ncrystal_ncmat2endf` command, or from the Python API. Using any of the interfaces the main parameters are:
* a configuration string that defines the material. This configuration string can be used to set the temperature (`temp=`), level of refinement of the library (`vdoslux=`), which scattering components are output (`comp=`), range of d-spacing for coherent elastic scattering (`dcutoff=` / `dcutoffup=`) among other parameters. [A full list can be found here](https://github.com/mctools/ncrystal/wiki/CfgRefDoc). 
* A name for the material. This is used to generate the filename of the output file. E.g. processing `Polyethylene_CH2.ncmat` with name "CH2" will produce files `tsl_H_in_CH2.endf` and `tsl_C_in_CH2.endf`.
* Options to manage the output: which directory to use, and whether files can be overwritten.
* ENDF metadata. The ENDF-6 format contains several metadata fields that could be used to store information about the evaluated nuclear data library that will contain the file, its authors, production and distribution dates among other things.
* Which approximation should be used to produce the thermal elastic reaction of the ENDF file. Three options are accepted:

  `mixed`: both the coherent elastic and incoherent elastic component of thermal scattering are saved in the ENDF file.
  `scaled`: for single elements, only the major component is saved and it is scaled to the total elastic cross section. For molecular systems, the element with the smallest incoherent cross section is used to store the coherent elastic component, and its incoherent elastic components is distributed among the other elements to match the total cross section of the compound.
  `greater`: only the major component of the scattering is saved.

These elastic options are described in detail in the [NJOY+NCrystal](https://doi.org/10.1016/j.nima.2021.166227) paper. `mixed` is the preferred option, but `scaled` is used as default as it ensures compatibility with older simulation codes.

## Commandline interface

Basic help:

```
$ ncrystal_ncmat2endf -h
usage: ncrystal_ncmat2endf CFGSTR [--elas MODE] [--name NAME] [--mdata DATA]
                           [<<additional options described below>>]

Script for creating a set of ENDF-6 thermal scattering files for the material
described by a particular NCrystal cfg-string.

The script uses the endf-parserpy package from IAEA to format and check the syntax
of the ENDF-6 file:

G. Schnabel, D. L. Aldama, R. Capote, https://doi.org/10.48550/arXiv.2312.08249

Note that while the handling of multiple temperatures in one ENDF-6 file is
supported via the --othertemps keyword, it is not recommended. This is because
NCrystal computes an optimal (alpha, beta) grid for each material and temperature,
while the ENDF format imposes the same grid on all temperatures.

Example invocations:

    $> ncrystal_ncmat2endf  "Al_sg225.ncmat;temp=350K"

    $> ncrystal_ncmat2endf  "Si_sg227.ncmat;temp=293.6K" -m MATNUM:Si:99 --now

    $> ncrystal_ncmat2endf  "ZnO_sg186_ZincOxide.ncmat;temp=293.15K" -n ZnO -e \
                            scaled -m "MATNUM:Zn:101,O:102"

    $> ncrystal_ncmat2endf  "Bi_sg166.ncmat;comp=inelas;temp=77K" -m "AUTH:J. Doe"

options:
  -h, --help            show this help message and exit
  -v, --verbose         Increase verbosity. Specify twice for additional verbosity.
  --quiet, -q           Silence non-error output.

required arguments:
  CFGSTR                NCrystal cfg-string defining the material.

Commonly used arguments:
  -n, --name NAME       Name of the material to be processed.If set ENDF files will
                        be named tsl_element_in_<NAME>.endf.
  -e, --elas MODE       Approximation used for the elastic component (default
                        "scaled, other options are "greater" and "mixed"). See
                        DOI:10.1016/j.nima.2021.166227 for meaning of modes.
  --mdata MDATA         JSON dictionary containing ENDF-6 metadata. Run with
                        --mdata=help for more information.
  -m KEY:VAL [KEY:VAL ...]
                        Add metadata entries. Run with --mdata=help for more info.
  --now                 Set metadata fields EDATE, DDATE and RDATE to current date.
  -d, --dir PATH        Directory for output files (default: current).
  -f, --force           Overwrite output files if they already exist (danger!)

Advanced expert-only arguments:
  --othertemps TVALS [TVALS ...]
                        Additional temperatures to process. As noted above this is
                        not normally recommended, and it is preferred to invoke the
                        script for each temperature independently using the "temp"
                        keyword in the cfg-string.
  --smin VALUE          Set the minimum value of S(alpha, beta) stored in MF7/MT4
  --emax EMAX           Maximum neutron energy covered by the scattering kernel
  --asymsab             Store S(a,b) in asymmetric form.
  --totsab              Store S(a,b) branches for positive and negative beta
```
Additional metadata:

```
$ ncrystal_ncmat2endf --mdata help
Meta-data for ENDF can be provided by the --mdata option, by specifying a JSON
dictionary like:

  --mdata='{ "LIBNAME" : "MySuperLib", "ALAB" : "MySuperLab" }'

Or by adding individual items with the -m option like:

  -m LIBNAME:MySuperLib -m AUTH:"J. Chadwick"

The list of supported meta-data keys and their meaning is:

        ALAB : Mnemonic for the originating laboratory.
        AUTH : Author(s) name(s).
     LIBNAME : Name of the nuclear data library.
        NLIB : Nuclear data library identifier (e.g. NLIB=0 for ENDF/B).
   REFERENCE : Primary reference for the evaluation.
        LREL : Nuclear data library release number.
        NVER : Nuclear data library version number.
      MATNUM : ENDF-6 MAT number assignment. Dictionary with string keys and int
               values that maps element symbols to MAT numbers, such as
               {"Zn":101,"O":102}. When setting this parameter it is also
               allowed to use a single string formatted like "Zn:101,O:102" See
               the report ENDF-102 Appendix C for numbering recommendations.
      ENDATE : Master File entry date in the form YYYYMMDD (only used for ENDF/B
               releases).
       EDATE : Evaluation date in the form MMMYY. The special string "NOW" can
               be used to select the current date.
       DDATE : Distribution date in the form MMMYY. The special string "NOW" can
               be used to select the current date.
       RDATE : Revision date in the form MMMYY. The special string "NOW" can be
               used to select the current date.
```


## Python API

The Python API can be accessed by importing the `NCrystal.ncmat2endf` module:
```py
import NCrystal.ncmat2endf
```

This module provides the `ncmat2endf()` function, and the `EndfMetaData` class:

```py
help(NCrystal.ncmat2endf.ncmat2endf)
```
```
Help on function ncmat2endf in module NCrystal.ncmat2endf:

ncmat2endf(
    ncmat_cfg,
    *,
    material_name=None,
    endf_metadata=None,
    othertemps=None,
    elastic_mode='scaled',
    include_gif=False,
    isotopic_expansion=False,
    force_save=False,
    smin=1e-100,
    emax=5.0,
    lasym=0,
    outdir='.',
    verbosity=1
)
       Generates a set of ENDF-6 thermal scattering files from an NCMAT
       cfg-string. Most important parameters are supported as arguments, but
       additional metadata parameters for the ENDF-6 format can be set by using
       the Python API and passing a custom EndfMetaData object or dictionary.

       The function allows to handle multiple temperatures in one ENDF-6 file via
       the othertemps parameter, but this is not recommended, because NCrystal
       computes an optimal (alpha, beta) grid for each material and temperature,
       while the ENDF format imposes the same grid on all temperatures.

       This function uses the endf-parserpy package from IAEA to format and check
       the syntax of the ENDF-6 file.

       G. Schnabel, D. L. Aldama, R. Capote, "How to explain ENDF-6 to computers:
       A formal ENDF format description language", arXiv:2312.08249,
       DOI:10.48550/arXiv.2312.08249

       Parameters
       ----------
       ncmat_cfg : str
           Filename of the ncmat file to convert

       material_name : str
           Name of the compound to be processed, to be used in the names of the
           produced ENDF files (e.g. the "CH2" in "tsl_H_in_CH2.endf"). For
           monoatomic materials this will default to nothing (e.g. "tsl_Al.endf"),
           and to "UnknownCompound" for polyatomic materials
           ("tsl_Al_in_UnknownCompound.endf").

    .  ENDF files will be named
           tsl_element_in_name.endf for compounds or tsl_element.endf for
           elements. E.g. tsl_H_in_CH2.endf or tsl_Cu.endf

       endf_metadata : EndfMetaData object or a dictionary
           Metadata parameters for the ENDF file.
           https://www.nndc.bnl.gov/endfdocs/ENDF-102-2023.pdf

       othertemps : int, float, tuple or list
           Temperature(s) in Kelvin to generate the nuclear data,
           in addition to the temperature defined in the cfg string.

       elastic_mode : str
           Treatment mode for the elastic component
           "greater" = only the greater elastic component
                       (coherent or incoherent) is saved
           "mixed"   = both the coherent and incoherent inelastic
                       components are saved
           "scaled"  = for monoatomic scatterers, the major component is
                       saved, scaled to the total bound XS
                       for polyatomic scatterers, coherent scattering for
                       the whole system is assigned to the
                       atom with minimum incoherent cross section, and its
                       incoherent contribution is distributed
                       among the other atoms

       include_gif: boolean
           Include the generalized information in MF=7/MT=451 in isotopes.

       isotopic_expansion: boolean
           Expand the information in MF=7/MT=451 in isotopes.

       force_save: boolean
           Overwrite existing file if it already exists.

       outdir : str, path
           Directory for output files.

       verbosity : int
           Level of verbosity of the output (0: quiet, max value: 3).

       Returns
       -------
       output_composition: list of (str, float)
           List of tuples containing the ENDF-6 files and
           their fraction in the composition.

```
```py
help(NCrystal.ncmat2endf.EndfMetaData)
```
```
Help on class EndfMetaData in module NCrystal.ncmat2endf:

class EndfMetaData(builtins.object)
 |  EndfMetaData(data=None)
 |
 |  Optional MetaData Parameters for the ENDF-6 file describing the origin
 |  and authorship of the file. For more information see the ENDF-6 format
 |  manual: https://www.nndc.bnl.gov/endfdocs/ENDF-102-2023.pdf
 |
 |  Methods defined here:
 |
 |  __init__(self, data=None)
 |      Initialise new EndfMetaData object, with default values of all
 |      parameters. If a data object is given in the form of a dictionary of
 |      (key,value) pairs, or another EndfMetaData object, the associated values
 |      will be updated accordingly.
 |
 |  __repr__(self)
 |      Return repr(self).
 |
 |  __str__(self)
 |      Return str(self).
 |
 |  get_value(self, name)
 |      Get value of parameter (naming is case insensitive).
 |
 |  set_all_dates_as_now(self)
 |      Set edate, ddate and rdate to the current date
 |
 |  set_value(self, name, value)
 |      Set value of named parameter (naming is case insensitive). The
 |      special value None can be used to revert a parameter to its default
 |      value.
 |
 |  to_dict(self)
 |      Returns dictionary with (key,value) pairs of all parameters and their
 |      values.
 |
 |  to_json(self)
 |      Returns string containing a JSON encoded dictionary with (key,value)
 |      pairs of all parameters and their values.
 |
 |  update_from_dict(self, data)
 |      Update parameters based on (key,value) pairs in dict. This is the
 |      same as calling .set_value(key,value) for all the entries. This method
 |      can also be called with data being an EndfMetaData object (essentially
 |      updating all values).
 |
 |  ----------------------------------------------------------------------
 |  Readonly properties defined here:
 |
 |  alab
 |      Mnemonic for the originating laboratory.
 |
 |  auth
 |      Author(s) name(s).
 |
 |  ddate
 |      Distribution date in the form MMMYY. The special string "NOW"
 |      can be used to select the current date.
 |
 |  edate
 |      Evaluation date in the form MMMYY. The special string "NOW"
 |      can be used to select the current date.
 |
 |  endate
 |      Master File entry date in the form YYYYMMDD (only used for ENDF/B
 |      releases).
 |
 |  libname
 |      Name of the nuclear data library.
 |
 |  lrel
 |      Nuclear data library release number.
 |
 |  matnum
 |      ENDF-6 MAT number assignment. Dictionary with string keys and int
 |      values that maps element symbols to MAT numbers, such as
 |      {"Zn":101,"O":102}. When setting this parameter it is also allowed
 |      to use a single string formatted like "Zn:101,O:102" See the report
 |      ENDF-102 Appendix C for numbering recommendations.
 |
 |  nlib
 |      Nuclear data library identifier (e.g. NLIB=0 for ENDF/B).
 |
 |  nver
 |      Nuclear data library version number.
 |
 |  rdate
 |      Revision date in the form MMMYY. The special string "NOW" can be used
 |      to select the current date.
 |
 |  reference
 |      Primary reference for the evaluation.
 |
 |  ----------------------------------------------------------------------
 |  Data descriptors defined here:
 |
 |  __dict__
 |      dictionary for instance variables
 |
 |  __weakref__
 |      list of weak references to the object

```

## Advanced options

Both the CLI and the Python API allow for "advanced" options:

* Other temperatures: the preferred way to specify the temperature is using the `temp=` parameter in the configuration string. This creates an $(\alpha, \beta)$ grid that is tailored for the specific material and temperature. The ENDF-6 format allow for multi-temperature files, in which a single $(\alpha, \beta)$ is used. In `ncmat2endf` this can be specified using the `othertemps=` option in the Python API or the ``--othertemps` argument in the CLI. The temperature obtained from the cfg-string will be used to generate the $(\alpha, \beta)$ grid, and the $S(\alpha, \beta)$ will be interpolated into it.
* Asymmetric $S(\alpha, \beta)$ files: the default ENDF-6 format stored one branch of the symmetrized $S(\alpha, \beta)$ table. The Python API option `lasym=` and the CLI arguments `--totsab` and `--asymsab` allow to save files in the non-symmetric format. This is particularly useful for very-cold materials, but it is currently not supported by the standard processing codes.
* Incident energy range and minimum $S(\alpha, \beta)$ value: the CLI arguments and Python API options `emax` and `smin` allow to control the maximum incident energy allowed in the file, and the minimum value of $S(\alpha, \beta)$  to be stored in the file. 

## Additional examples

*Link to ncrystal-notebooks*

## References

- J.I. Marquez Damian, T. Kittelmann, D. Di Julio, S. Xu, D. Roubtsov and G. Muhrer. Open source pipelines for thermal scattering data generation: from NCrystal to ENDF-6, 16th Conference of Nuclear Data for Science and Technology, Madrid, June 2025.
- G. Schnabel, D. L. Aldama, R. Capote, How to explain ENDF-6 to computers: A formal ENDF format description language, https://doi.org/10.48550/arXiv.2312.08249
- K. Ramić, J.I. Marquez Damian, T. Kittelmann, D.D. Di Julio, D. Campi, M. Bernasconi, G. Gorini and V. Santoro. NJOY+ NCrystal: An open-source tool for creating thermal neutron scattering libraries with mixed elastic support. Nuclear Instruments and Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated Equipment, 1027, p.166227 (2022).
