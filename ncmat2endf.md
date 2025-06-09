
*WARNING: This page concerns an upcoming feature for NCrystal 4.2.0 and is under construction*

`Ncmat2endf` is a tool to export NCrystal models into the [ENDF-6 format](https://www.nndc.bnl.gov/endfdocs/ENDF-102-2023.pdf), to be processed and used by radiation transport codes that could not NCrystal directly. This tool replaces [NJOY+NCrystal](https://doi.org/10.1016/j.nima.2021.166227). `ncmat2endf` is written in Python, and uses [`endf-parserpy`](https://endf-parserpy.readthedocs.io/) to format and output the ENDF files. This ensures compatibility with the ENDF-6 format. Processing of the ENDF files to be used in radiation transport calculations can be done with [`NJOY`](https://github.com/njoy/NJOY2016) or other processing tools.

`ncmat2endf` can be called from the command line interface using the `ncrystal_ncmat2endf` command, or from the Python API. Using any of the interfaces the main parameters are:
* a configuration string that defines the material. This configuration string can be used to set the temperature (`temp=`), level of refinement of the library (`vdoslux=`), which scattering components are output (`comp=`), range of d-spacing for coherent elastic scattering (`dcutoff=` / `dcutoffup=`) among other parameters. [A full list can be found here](https://github.com/mctools/ncrystal/wiki/CfgRefDoc). 
* A name for the material. This is used to generate the filename of the output file. E.g. processing `Polyethylene_CH2.ncmat` with name "CH2" will produce files `tsl_H_in_CH2.endf` and `tsl_C_in_CH2.endf`.
* Options to manage the output: which directory to use, and whether files can be overwritten.
* ENDF metadata. The ENDF-6 format contains several metadata fields that could be used to store information about the evaluated nuclear data library that will contain the file, its authors, production and distribution dates among other things.
* Which approximation should be used to produce the thermal elastic reaction of the ENDF file. Three options are accepted:

  `mixed`: both the coherent elastic and incoherent elastic component of thermal scattering are saved in the ENDF file.

  `scaled`: for single elements, only the major elastic component is saved and it is scaled to the total elastic cross section. For molecular systems, the element with the smallest incoherent cross section is used to store the coherent elastic component, and its incoherent elastic components is distributed among the other elements to match the total cross section of the compound.

  `greater`: only the major component of elastic scattering is saved.

These elastic options are described in detail in the [NJOY+NCrystal](https://doi.org/10.1016/j.nima.2021.166227) paper. `Mixed` is the preferred option, but `scaled` is used as default as it ensures compatibility with older simulation codes.

## Python API

The Python API can be accessed by importing the `NCrystal.ncmat2endf` module. This provides the `ncmat2endf()` function, and the `EndfMetaData` class. This class can be used to provide the metadata fields of the ENDF-6 format (MF=1 / MT=451).

As an example, we will export the files for aluminum metal, setting the laboratory name to IAEA, the author to Marie Curie, and assign ENDF material number 113 to Al. We will also set the evaluation, revision and distribution dates to the current month:

```py
from NCrystal import ncmat2endf
m = ncmat2endf.EndfMetaData()
m.update_from_dict({'alab':'IAEA', 'auth': 'Marie Curie',
                    'matnum':{'Al':113}, 'libname':'IAEA-TSL'})
m.set_all_dates_as_now()
res = ncmat2endf.ncmat2endf('Al_sg225.ncmat;temp=293.6K',
                            endf_metadata=m,
                            material_name='Al-metal', force=True)
```
The `ncmat2endf()` function returns a dictionary which contains the composition, temperature and density of the material:
```py
print(res)
```
```
{'density': 2.6986455176922477,
 'files': [{'component': 'Al',
            'file': 'tsl_Al_in_Al-metal.endf',
            'fraction': 1.0}],
 'temperature': 293.6}
```

## Commandline interface

The same functionality can be accessed in using the `ncrystal_ncmat2endf` command. The `--mdata` or `-m` allows to input the metadata.

```sh
ncrystal_ncmat2endf 'Al_sg225.ncmat;temp=293.6K' --name 'Al-metal' -f --now \
      -m alab:IAEA -m auth:'Marie Curie' -m matnum:Al:113 -m libname:IAEA-TSL
```

The composition can be saved into a JSON file with the `--index` option.

## Advanced options

Both the CLI and the Python API allow for "advanced" options:

* Other temperatures: the preferred way to specify the temperature is using the `temp=` parameter in the configuration string. This creates an $(\alpha, \beta)$ grid that is tailored for the specific material and temperature. The ENDF-6 format allow for multi-temperature files, in which a single $(\alpha, \beta)$ is used. In `ncmat2endf` this can be specified using the `othertemps=` option in the Python API or the `--othertemps` argument in the CLI. The temperature obtained from the cfg-string will be used to generate the $(\alpha, \beta)$ grid, and the $S(\alpha, \beta)$ will be interpolated into it.
* Asymmetric $S(\alpha, \beta)$ files: the default ENDF-6 format stored one branch of the symmetrized $S(\alpha, \beta)$ table. The Python API option `lasym=` and the CLI arguments `--totsab` and `--asymsab` allow to save files in the non-symmetric format. This is particularly useful for very-cold materials, but it is currently not supported by the standard processing codes.
* Incident energy range and minimum $S(\alpha, \beta)$ value: the CLI arguments and Python API options `emax` and `smin` allow to control the maximum incident energy allowed in the file, and the minimum value of $S(\alpha, \beta)$  to be stored in the file. 

## Additional examples

*Link to ncrystal-notebooks*

## References

- J.I. Marquez Damian, T. Kittelmann, D. Di Julio, S. Xu, D. Roubtsov and G. Muhrer. Open source pipelines for thermal scattering data generation: from NCrystal to ENDF-6, 16th Conference of Nuclear Data for Science and Technology, Madrid, June 2025.
- G. Schnabel, D. L. Aldama, R. Capote, How to explain ENDF-6 to computers: A formal ENDF format description language, https://doi.org/10.48550/arXiv.2312.08249
- K. Ramić, J.I. Marquez Damian, T. Kittelmann, D.D. Di Julio, D. Campi, M. Bernasconi, G. Gorini and V. Santoro. NJOY+ NCrystal: An open-source tool for creating thermal neutron scattering libraries with mixed elastic support. Nuclear Instruments and Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated Equipment, 1027, p.166227 (2022).
