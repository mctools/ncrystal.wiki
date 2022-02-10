# Table of Contents

* [NCrystal](#NCrystal)
  * [NCException](#NCrystal.NCException)
  * [decodecfg\_packfact](#NCrystal.decodecfg_packfact)
  * [decodecfg\_vdoslux](#NCrystal.decodecfg_vdoslux)
  * [createVDOSDebye](#NCrystal.createVDOSDebye)
  * [RCBase](#NCrystal.RCBase)
    * [\_\_init\_\_](#NCrystal.RCBase.__init__)
    * [refCount](#NCrystal.RCBase.refCount)
  * [nc\_assert](#NCrystal.nc_assert)
  * [AtomData](#NCrystal.AtomData)
    * [\_\_init\_\_](#NCrystal.AtomData.__init__)
    * [averageMassAMU](#NCrystal.AtomData.averageMassAMU)
    * [coherentScatLen](#NCrystal.AtomData.coherentScatLen)
    * [coherentScatLenFM](#NCrystal.AtomData.coherentScatLenFM)
    * [coherentXS](#NCrystal.AtomData.coherentXS)
    * [incoherentXS](#NCrystal.AtomData.incoherentXS)
    * [scatteringXS](#NCrystal.AtomData.scatteringXS)
    * [captureXS](#NCrystal.AtomData.captureXS)
    * [freeScatteringXS](#NCrystal.AtomData.freeScatteringXS)
    * [freeCoherentXS](#NCrystal.AtomData.freeCoherentXS)
    * [freeIncoherentXS](#NCrystal.AtomData.freeIncoherentXS)
    * [isNaturalElement](#NCrystal.AtomData.isNaturalElement)
    * [isSingleIsotope](#NCrystal.AtomData.isSingleIsotope)
    * [isComposite](#NCrystal.AtomData.isComposite)
    * [isElement](#NCrystal.AtomData.isElement)
    * [Z](#NCrystal.AtomData.Z)
    * [elementName](#NCrystal.AtomData.elementName)
    * [A](#NCrystal.AtomData.A)
    * [Component](#NCrystal.AtomData.Component)
    * [nComponents](#NCrystal.AtomData.nComponents)
    * [getComponent](#NCrystal.AtomData.getComponent)
    * [getAllComponents](#NCrystal.AtomData.getAllComponents)
    * [displayLabel](#NCrystal.AtomData.displayLabel)
    * [isTopLevel](#NCrystal.AtomData.isTopLevel)
    * [description](#NCrystal.AtomData.description)
  * [StateOfMatter](#NCrystal.StateOfMatter)
  * [Info](#NCrystal.Info)
    * [\_\_init\_\_](#NCrystal.Info.__init__)
    * [getUniqueID](#NCrystal.Info.getUniqueID)
    * [isSinglePhase](#NCrystal.Info.isSinglePhase)
    * [isMultiPhase](#NCrystal.Info.isMultiPhase)
    * [getPhases](#NCrystal.Info.getPhases)
    * [stateOfMatter](#NCrystal.Info.stateOfMatter)
    * [isCrystalline](#NCrystal.Info.isCrystalline)
    * [hasComposition](#NCrystal.Info.hasComposition)
    * [getComposition](#NCrystal.Info.getComposition)
    * [dump](#NCrystal.Info.dump)
    * [hasTemperature](#NCrystal.Info.hasTemperature)
    * [getTemperature](#NCrystal.Info.getTemperature)
    * [hasGlobalDebyeTemperature](#NCrystal.Info.hasGlobalDebyeTemperature)
    * [getGlobalDebyeTemperature](#NCrystal.Info.getGlobalDebyeTemperature)
    * [hasAtomDebyeTemp](#NCrystal.Info.hasAtomDebyeTemp)
    * [hasDebyeTemperature](#NCrystal.Info.hasDebyeTemperature)
    * [hasAnyDebyeTemperature](#NCrystal.Info.hasAnyDebyeTemperature)
    * [getDebyeTemperatureByElement](#NCrystal.Info.getDebyeTemperatureByElement)
    * [hasDensity](#NCrystal.Info.hasDensity)
    * [getDensity](#NCrystal.Info.getDensity)
    * [hasNumberDensity](#NCrystal.Info.hasNumberDensity)
    * [getNumberDensity](#NCrystal.Info.getNumberDensity)
    * [hasXSectAbsorption](#NCrystal.Info.hasXSectAbsorption)
    * [getXSectAbsorption](#NCrystal.Info.getXSectAbsorption)
    * [hasXSectFree](#NCrystal.Info.hasXSectFree)
    * [getXSectFree](#NCrystal.Info.getXSectFree)
    * [getSLD](#NCrystal.Info.getSLD)
    * [hasStructureInfo](#NCrystal.Info.hasStructureInfo)
    * [getStructureInfo](#NCrystal.Info.getStructureInfo)
    * [AtomInfo](#NCrystal.Info.AtomInfo)
    * [hasAtomInfo](#NCrystal.Info.hasAtomInfo)
    * [hasAtomMSD](#NCrystal.Info.hasAtomMSD)
    * [hasAtomPositions](#NCrystal.Info.hasAtomPositions)
    * [hasPerElementDebyeTemperature](#NCrystal.Info.hasPerElementDebyeTemperature)
    * [getAtomInfo](#NCrystal.Info.getAtomInfo)
    * [hasHKLInfo](#NCrystal.Info.hasHKLInfo)
    * [nHKL](#NCrystal.Info.nHKL)
    * [hklDLower](#NCrystal.Info.hklDLower)
    * [hklDUpper](#NCrystal.Info.hklDUpper)
    * [hklList](#NCrystal.Info.hklList)
    * [getBraggThreshold](#NCrystal.Info.getBraggThreshold)
    * [dspacingFromHKL](#NCrystal.Info.dspacingFromHKL)
    * [DynamicInfo](#NCrystal.Info.DynamicInfo)
    * [DI\_Sterile](#NCrystal.Info.DI_Sterile)
    * [DI\_FreeGas](#NCrystal.Info.DI_FreeGas)
    * [DI\_ScatKnl](#NCrystal.Info.DI_ScatKnl)
    * [DI\_ScatKnlDirect](#NCrystal.Info.DI_ScatKnlDirect)
    * [DI\_VDOS](#NCrystal.Info.DI_VDOS)
    * [DI\_VDOSDebye](#NCrystal.Info.DI_VDOSDebye)
    * [hasDynamicInfo](#NCrystal.Info.hasDynamicInfo)
    * [getDynamicInfoList](#NCrystal.Info.getDynamicInfoList)
    * [getAllCustomSections](#NCrystal.Info.getAllCustomSections)
  * [Process](#NCrystal.Process)
    * [getCalcName](#NCrystal.Process.getCalcName)
    * [getName](#NCrystal.Process.getName)
    * [getUniqueID](#NCrystal.Process.getUniqueID)
    * [domain](#NCrystal.Process.domain)
    * [isNonOriented](#NCrystal.Process.isNonOriented)
    * [isOriented](#NCrystal.Process.isOriented)
    * [crossSection](#NCrystal.Process.crossSection)
    * [crossSectionIsotropic](#NCrystal.Process.crossSectionIsotropic)
    * [xsect](#NCrystal.Process.xsect)
    * [getSummary](#NCrystal.Process.getSummary)
    * [dump](#NCrystal.Process.dump)
  * [Absorption](#NCrystal.Absorption)
    * [\_\_init\_\_](#NCrystal.Absorption.__init__)
    * [clone](#NCrystal.Absorption.clone)
  * [Scatter](#NCrystal.Scatter)
    * [\_\_init\_\_](#NCrystal.Scatter.__init__)
    * [clone](#NCrystal.Scatter.clone)
    * [sampleScatter](#NCrystal.Scatter.sampleScatter)
    * [sampleScatterIsotropic](#NCrystal.Scatter.sampleScatterIsotropic)
    * [generateScattering](#NCrystal.Scatter.generateScattering)
    * [generateScatteringNonOriented](#NCrystal.Scatter.generateScatteringNonOriented)
    * [scatter](#NCrystal.Scatter.scatter)
    * [genscat](#NCrystal.Scatter.genscat)
    * [rngSupportsStateManipulation](#NCrystal.Scatter.rngSupportsStateManipulation)
    * [getRNGState](#NCrystal.Scatter.getRNGState)
    * [setRNGState](#NCrystal.Scatter.setRNGState)
  * [createInfo](#NCrystal.createInfo)
  * [createScatter](#NCrystal.createScatter)
  * [createScatterIndependentRNG](#NCrystal.createScatterIndependentRNG)
  * [createAbsorption](#NCrystal.createAbsorption)
  * [directMultiCreate](#NCrystal.directMultiCreate)
  * [registerInMemoryFileData](#NCrystal.registerInMemoryFileData)
  * [wl2ekin](#NCrystal.wl2ekin)
  * [ekin2wl](#NCrystal.ekin2wl)
  * [ekin2ksq](#NCrystal.ekin2ksq)
  * [wl2k](#NCrystal.wl2k)
  * [wl2ksq](#NCrystal.wl2ksq)
  * [clearCaches](#NCrystal.clearCaches)
  * [clearInfoCaches](#NCrystal.clearInfoCaches)
  * [disableCaching](#NCrystal.disableCaching)
  * [enableCaching](#NCrystal.enableCaching)
  * [hasFactory](#NCrystal.hasFactory)
  * [formatVectorForNCMAT](#NCrystal.formatVectorForNCMAT)
  * [setDefaultRandomGenerator](#NCrystal.setDefaultRandomGenerator)
  * [atomDB](#NCrystal.atomDB)
  * [iterateAtomDB](#NCrystal.iterateAtomDB)
  * [FileListEntry](#NCrystal.FileListEntry)
    * [name](#NCrystal.FileListEntry.name)
    * [source](#NCrystal.FileListEntry.source)
    * [factName](#NCrystal.FileListEntry.factName)
    * [priority](#NCrystal.FileListEntry.priority)
    * [fullKey](#NCrystal.FileListEntry.fullKey)
  * [browseFiles](#NCrystal.browseFiles)
  * [TextData](#NCrystal.TextData)
    * [\_\_init\_\_](#NCrystal.TextData.__init__)
    * [uid](#NCrystal.TextData.uid)
    * [dataType](#NCrystal.TextData.dataType)
    * [description](#NCrystal.TextData.description)
    * [rawData](#NCrystal.TextData.rawData)
    * [lastKnownOnDiskLocation](#NCrystal.TextData.lastKnownOnDiskLocation)
    * [\_\_iter\_\_](#NCrystal.TextData.__iter__)
  * [createTextData](#NCrystal.createTextData)
  * [getFileContents](#NCrystal.getFileContents)
  * [addCustomSearchDirectory](#NCrystal.addCustomSearchDirectory)
  * [removeCustomSearchDirectories](#NCrystal.removeCustomSearchDirectories)
  * [removeAllDataSources](#NCrystal.removeAllDataSources)
  * [enableAbsolutePaths](#NCrystal.enableAbsolutePaths)
  * [enableRelativePaths](#NCrystal.enableRelativePaths)
  * [enableStandardSearchPath](#NCrystal.enableStandardSearchPath)
  * [enableStandardDataLibrary](#NCrystal.enableStandardDataLibrary)
  * [browsePlugins](#NCrystal.browsePlugins)
  * [debyeIsotropicMSD](#NCrystal.debyeIsotropicMSD)
  * [debyeTempFromIsotropicMSD](#NCrystal.debyeTempFromIsotropicMSD)
  * [analyseVDOS](#NCrystal.analyseVDOS)
  * [normaliseCfg](#NCrystal.normaliseCfg)
  * [decodeCfg](#NCrystal.decodeCfg)
  * [generateCfgStrDoc](#NCrystal.generateCfgStrDoc)
  * [test](#NCrystal.test)

<a id="NCrystal"></a>

# NCrystal

Python module for using the NCrystal library for thermal neutron transport in crystals

Please find more information about NCrystal at the website:

   https://mctools.github.io/ncrystal/

In particular, a small example using the NCrystal python module can be found at:

   https://github.com/mctools/ncrystal/blob/master/examples/ncrystal_example_py

A substantial effort went into developing NCrystal. If you use it for your work,
we would appreciate it if you would use the following reference in your work:

  X.-X. Cai and T. Kittelmann, NCrystal: A library for thermal neutron
  transport, Computer Physics Communications 246 (2020) 106851,
  https://doi.org/10.1016/j.cpc.2019.07.015

For work benefitting from our inelastic physics, we furthermore request that you
additionally also use the following reference in your work:

  X.-X. Cai, T. Kittelmann, et. al., "Rejection-based sampling of inelastic
  neutron scattering", Journal of Computational Physics 380 (2019) 400-407,
  https://doi.org/10.1016/j.jcp.2018.11.043

For detailed usage conditions and licensing of this open source project, see:

   https://github.com/mctools/ncrystal/blob/master/NOTICE
   https://github.com/mctools/ncrystal/blob/master/LICENSE
   https://github.com/mctools/ncrystal/blob/master/ncrystal_extra/LICENSE

<a id="NCrystal.NCException"></a>

## NCException Objects

```python
class NCException(RuntimeError)
```

Base class for all exceptions raised by NCrystal code

<a id="NCrystal.decodecfg_packfact"></a>

#### decodecfg\_packfact

```python
def decodecfg_packfact(cfgstr)
```

OBSOLETE FUNCTION (always returns 1.0 now).

<a id="NCrystal.decodecfg_vdoslux"></a>

#### decodecfg\_vdoslux

```python
def decodecfg_vdoslux(cfgstr)
```

Extract vdoslux value from cfgstr

<a id="NCrystal.createVDOSDebye"></a>

#### createVDOSDebye

```python
def createVDOSDebye(debye_temperature)
```

Create simplified VDOS according to the Debye model

<a id="NCrystal.RCBase"></a>

## RCBase Objects

```python
class RCBase()
```

Base class for all NCrystal objects

<a id="NCrystal.RCBase.__init__"></a>

#### \_\_init\_\_

```python
def __init__(rawobj)
```

internal usage only

<a id="NCrystal.RCBase.refCount"></a>

#### refCount

```python
def refCount()
```

Access reference count of wrapped C++ object

<a id="NCrystal.nc_assert"></a>

#### nc\_assert

```python
def nc_assert(b, msg="")
```

Assertion which throws NCLogicError on failure

<a id="NCrystal.AtomData"></a>

## AtomData Objects

```python
class AtomData(RCBase)
```

Class providing physical constants related to a particular mix of
isotopes. This can be used to represent elements (i.e. all isotopes having
same Z) in either natural or enriched form, but can also be used to
represent atoms in doped crystals. E.g. if a small fraction (0.1%) of
Cr-ions replace some Al-ions in a Al2O3 lattice, the AtomData could
represent a mix of 0.1% Cr and 99.9% Al.

<a id="NCrystal.AtomData.__init__"></a>

#### \_\_init\_\_

```python
def __init__(rawobj)
```

internal usage only

<a id="NCrystal.AtomData.averageMassAMU"></a>

#### averageMassAMU

```python
def averageMassAMU()
```

Atomic mass in Daltons (averaged appropriately over constituents)

<a id="NCrystal.AtomData.coherentScatLen"></a>

#### coherentScatLen

```python
def coherentScatLen()
```

Coherent scattering length in sqrt(barn)=10fm

<a id="NCrystal.AtomData.coherentScatLenFM"></a>

#### coherentScatLenFM

```python
def coherentScatLenFM()
```

Coherent scattering length in fm

<a id="NCrystal.AtomData.coherentXS"></a>

#### coherentXS

```python
def coherentXS()
```

Bound coherent cross section in barn. Same as 4*pi*coherentScatLen()**2

<a id="NCrystal.AtomData.incoherentXS"></a>

#### incoherentXS

```python
def incoherentXS()
```

Bound incoherent cross section in barn

<a id="NCrystal.AtomData.scatteringXS"></a>

#### scatteringXS

```python
def scatteringXS()
```

Bound scattering cross section in barn (same as coherentXS()+incoherentXS())

<a id="NCrystal.AtomData.captureXS"></a>

#### captureXS

```python
def captureXS()
```

Absorption cross section in barn

<a id="NCrystal.AtomData.freeScatteringXS"></a>

#### freeScatteringXS

```python
def freeScatteringXS()
```

Free scattering cross section in barn (same as freeCoherentXS()+freeIncoherentXS())

<a id="NCrystal.AtomData.freeCoherentXS"></a>

#### freeCoherentXS

```python
def freeCoherentXS()
```

Free coherent cross section in barn.

<a id="NCrystal.AtomData.freeIncoherentXS"></a>

#### freeIncoherentXS

```python
def freeIncoherentXS()
```

Free incoherent cross section in barn.

<a id="NCrystal.AtomData.isNaturalElement"></a>

#### isNaturalElement

```python
def isNaturalElement()
```

Natural element with no composition.

<a id="NCrystal.AtomData.isSingleIsotope"></a>

#### isSingleIsotope

```python
def isSingleIsotope()
```

Single isotope with no composition.

<a id="NCrystal.AtomData.isComposite"></a>

#### isComposite

```python
def isComposite()
```

Composite definition. See nComponents(), getComponent() and components property

<a id="NCrystal.AtomData.isElement"></a>

#### isElement

```python
def isElement()
```

If number of protons per nuclei is well defined. This is true for natural
elements, single isotopes, and composites where all components
have the same number of protons per nuclei.

<a id="NCrystal.AtomData.Z"></a>

#### Z

```python
def Z()
```

Number of protons per nuclei (0 if not well defined).

<a id="NCrystal.AtomData.elementName"></a>

#### elementName

```python
def elementName()
```

If Z()!=0, this returns the corresponding element name ('H', 'He', ...).
Returns empty string when Z() is 0.

<a id="NCrystal.AtomData.A"></a>

#### A

```python
def A()
```

Number of nucleons per nuclei (0 if not well defined or natural element).

<a id="NCrystal.AtomData.Component"></a>

## Component Objects

```python
class Component()
```

<a id="NCrystal.AtomData.Component.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fr, ad)
```

internal usage only

<a id="NCrystal.AtomData.Component.fraction"></a>

#### fraction

```python
@property
def fraction()
```

Fraction (by count) of component in mixture

<a id="NCrystal.AtomData.Component.data"></a>

#### data

```python
@property
def data()
```

AtomData of component

<a id="NCrystal.AtomData.nComponents"></a>

#### nComponents

```python
def nComponents()
```

Number of sub-components in a mixture

<a id="NCrystal.AtomData.getComponent"></a>

#### getComponent

```python
def getComponent(icomponent)
```

Get component in a mixture

<a id="NCrystal.AtomData.getAllComponents"></a>

#### getAllComponents

```python
def getAllComponents()
```

Get list of all components

<a id="NCrystal.AtomData.displayLabel"></a>

#### displayLabel

```python
def displayLabel()
```

Short label which unique identifies an atom role within a particular material.

<a id="NCrystal.AtomData.isTopLevel"></a>

#### isTopLevel

```python
def isTopLevel()
```

Whether or not AtomData appears directly on an Info object (if not, it must
be a component (direct or indirect) of a top level AtomData object

<a id="NCrystal.AtomData.description"></a>

#### description

```python
def description(includeValues=True)
```

Returns description of material as a string, with or without values.

<a id="NCrystal.StateOfMatter"></a>

## StateOfMatter Objects

```python
class StateOfMatter(enum.Enum)
```

State of matter. Note that Solid's might be either amorphous or crystalline.

<a id="NCrystal.Info"></a>

## Info Objects

```python
class Info(RCBase)
```

Class representing information about a given material.

Objects might represent either multi- or single phase
materials. Multi-phase objects contain a list of phases (which might
themselves be either single or multi-phase objects). Most other fields
(structure, hkl lists, dynamics, etc.) are single-phase specific and will
be unavailable on multiphase-phase objects. Exceptions are phase-structure
information (todo) which is only available on multi-phase objects, and
fields which are available for both multi- and single-phase objects such as
density, composition, temperature, and state of matter (where such are well
defined).

<a id="NCrystal.Info.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfgstr)
```

create Info object based on cfg-string (same as using createInfo(cfgstr))

<a id="NCrystal.Info.getUniqueID"></a>

#### getUniqueID

```python
def getUniqueID()
```

Unique identifier of object (UID).

<a id="NCrystal.Info.isSinglePhase"></a>

#### isSinglePhase

```python
def isSinglePhase()
```

Single phase object.

<a id="NCrystal.Info.isMultiPhase"></a>

#### isMultiPhase

```python
def isMultiPhase()
```

Multi phase object.

<a id="NCrystal.Info.getPhases"></a>

#### getPhases

```python
def getPhases()
```

Daughter phases in a multi-phase object. Returns a list of fractions and Info
objects of the daughter phases, in the format [(fraction_i,daughter_i),...]

<a id="NCrystal.Info.stateOfMatter"></a>

#### stateOfMatter

```python
def stateOfMatter()
```

State of matter, i.e. Solid, Liquid, Gas, ... as per the options in the
StateOfMatter class. Note that the .isCrystalline() method can be used
to additionally distinguish between amorphous and crystalline
solids. Return value is an enum object, whose .name() method can be used
in case a string value is desired.

<a id="NCrystal.Info.isCrystalline"></a>

#### isCrystalline

```python
def isCrystalline()
```

Whether or not object is crystalline (i.e. has unit cell structure or list of
reflection planes).

<a id="NCrystal.Info.hasComposition"></a>

#### hasComposition

```python
def hasComposition()
```

OBSOLETE FUNCTION (always available now).

<a id="NCrystal.Info.getComposition"></a>

#### getComposition

```python
def getComposition()
```

Get basic composition as list of (fraction,AtomData). For a single-phase
object, the list is always consistent with AtomInfo/DynInfo (if
present).

<a id="NCrystal.Info.dump"></a>

#### dump

```python
def dump(verbose=False)
```

Dump contained information to standard output

<a id="NCrystal.Info.hasTemperature"></a>

#### hasTemperature

```python
def hasTemperature()
```

Whether or not material has a temperature available

<a id="NCrystal.Info.getTemperature"></a>

#### getTemperature

```python
def getTemperature()
```

Material temperature (in kelvin)

<a id="NCrystal.Info.hasGlobalDebyeTemperature"></a>

#### hasGlobalDebyeTemperature

```python
def hasGlobalDebyeTemperature()
```

OBSOLETE FUNCTION: The concept of global versus per-element Debye
temperatures has been removed. Please iterate over AtomInfo objects
instead (see getAtomInfos() function) and get the Debye Temperature
from those. This function will be removed in a future release.

<a id="NCrystal.Info.getGlobalDebyeTemperature"></a>

#### getGlobalDebyeTemperature

```python
def getGlobalDebyeTemperature()
```

OBSOLETE FUNCTION: The concept of global versus per-element Debye
temperatures has been removed. Please iterate over AtomInfo objects
instead (see getAtomInfos() function) and get the Debye Temperature
from those. Calling this function will always result in an exception
thrown for now, and the function will be removed in a future release..

<a id="NCrystal.Info.hasAtomDebyeTemp"></a>

#### hasAtomDebyeTemp

```python
def hasAtomDebyeTemp()
```

Whether AtomInfo objects are present and have Debye temperatures available
(they will either all have them available, or none of them will have
them available).

<a id="NCrystal.Info.hasDebyeTemperature"></a>

#### hasDebyeTemperature

```python
def hasDebyeTemperature()
```

Alias for hasAtomDebyeTemp().

<a id="NCrystal.Info.hasAnyDebyeTemperature"></a>

#### hasAnyDebyeTemperature

```python
def hasAnyDebyeTemperature()
```

OBSOLETE FUNCTION which will be removed in a future release. Please
call hasDebyeTemperature() instead.

<a id="NCrystal.Info.getDebyeTemperatureByElement"></a>

#### getDebyeTemperatureByElement

```python
def getDebyeTemperatureByElement(atomdata)
```

OBSOLETE FUNCTION which will be removed in a future release. Please access
the AtomInfo objects instead and query the Debye temperature there.

<a id="NCrystal.Info.hasDensity"></a>

#### hasDensity

```python
def hasDensity()
```

OBSOLETE FUNCTION (densities are now always available).

<a id="NCrystal.Info.getDensity"></a>

#### getDensity

```python
def getDensity()
```

Get density in g/cm^3. See also getNumberDensity().

<a id="NCrystal.Info.hasNumberDensity"></a>

#### hasNumberDensity

```python
def hasNumberDensity()
```

OBSOLETE FUNCTION (densities are now always available).

<a id="NCrystal.Info.getNumberDensity"></a>

#### getNumberDensity

```python
def getNumberDensity()
```

Get number density in atoms/angstrom^3. See also getDensity().

<a id="NCrystal.Info.hasXSectAbsorption"></a>

#### hasXSectAbsorption

```python
def hasXSectAbsorption()
```

OBSOLETE FUNCTION

<a id="NCrystal.Info.getXSectAbsorption"></a>

#### getXSectAbsorption

```python
def getXSectAbsorption()
```

Absorption cross section in barn (at 2200m/s)

<a id="NCrystal.Info.hasXSectFree"></a>

#### hasXSectFree

```python
def hasXSectFree()
```

OBSOLETE FUNCTION

<a id="NCrystal.Info.getXSectFree"></a>

#### getXSectFree

```python
def getXSectFree()
```

Saturated (free) scattering cross section in barn in the high-E limit

<a id="NCrystal.Info.getSLD"></a>

#### getSLD

```python
def getSLD()
```

Get scattering length density in 1e-6/Aa^2

<a id="NCrystal.Info.hasStructureInfo"></a>

#### hasStructureInfo

```python
def hasStructureInfo()
```

Whether or not material has crystal structure information available.

<a id="NCrystal.Info.getStructureInfo"></a>

#### getStructureInfo

```python
def getStructureInfo()
```

Information about crystal structure.

<a id="NCrystal.Info.AtomInfo"></a>

## AtomInfo Objects

```python
class AtomInfo()
```

Class with information about a particular atom in a unit cell, including the
composition of atoms, positions, Debye temperature, and mean-squared-displacements.

<a id="NCrystal.Info.AtomInfo.__init__"></a>

#### \_\_init\_\_

```python
def __init__(theinfoobj, atomidx, n, dt, msd, pos)
```

For internal usage only.

<a id="NCrystal.Info.AtomInfo.correspondingDynamicInfo"></a>

#### correspondingDynamicInfo

```python
def correspondingDynamicInfo()
```

Get corresponding DynamicInfo object from the same Info object. Returns None if Info object does not have dynamic info available

<a id="NCrystal.Info.AtomInfo.atomData"></a>

#### atomData

```python
@property
def atomData()
```

Return AtomData object with details about composition and relevant physics constants

<a id="NCrystal.Info.AtomInfo.count"></a>

#### count

```python
@property
def count()
```

Number of atoms of this type per unit cell

<a id="NCrystal.Info.AtomInfo.debyeTemperature"></a>

#### debyeTemperature

```python
@property
def debyeTemperature()
```

The Debye Temperature of the atom (kelvin). Returns None if not available.

<a id="NCrystal.Info.AtomInfo.meanSquaredDisplacement"></a>

#### meanSquaredDisplacement

```python
@property
def meanSquaredDisplacement()
```

The mean-squared-displacement of the atom (angstrom^2). Returns None if not
available.

<a id="NCrystal.Info.AtomInfo.positions"></a>

#### positions

```python
@property
def positions()
```

List (tuple actually) of positions of this atom in the unit cell. Each
entry is given as a tuple of three values, (x,y,z)

<a id="NCrystal.Info.AtomInfo.atomIndex"></a>

#### atomIndex

```python
@property
def atomIndex()
```

Index of atom on this material

<a id="NCrystal.Info.hasAtomInfo"></a>

#### hasAtomInfo

```python
def hasAtomInfo()
```

Whether or no getAtomInfo()/atominfos are available

<a id="NCrystal.Info.hasAtomMSD"></a>

#### hasAtomMSD

```python
def hasAtomMSD()
```

Whether AtomInfo objects have mean-square-displacements available

<a id="NCrystal.Info.hasAtomPositions"></a>

#### hasAtomPositions

```python
def hasAtomPositions()
```

OBSOLETE FUNCTION: AtomInfo objects now always have positions
available. Returns same as hasAtomInfo(). Will be removed in a future
release.

<a id="NCrystal.Info.hasPerElementDebyeTemperature"></a>

#### hasPerElementDebyeTemperature

```python
def hasPerElementDebyeTemperature()
```

OBSOLETE FUNCTION which will be removed in a future
release. Please use hasAtomDebyeTemp() instead.

<a id="NCrystal.Info.getAtomInfo"></a>

#### getAtomInfo

```python
def getAtomInfo()
```

Get list of AtomInfo objects, one for each atom. Returns empty list if unavailable.

<a id="NCrystal.Info.hasHKLInfo"></a>

#### hasHKLInfo

```python
def hasHKLInfo()
```

Whether or not material has lists of HKL-plane info available

<a id="NCrystal.Info.nHKL"></a>

#### nHKL

```python
def nHKL()
```

Number of HKL planes available (grouped into families with similar d-spacing and f-squared)

<a id="NCrystal.Info.hklDLower"></a>

#### hklDLower

```python
def hklDLower()
```

Lower d-spacing cutoff (angstrom).

<a id="NCrystal.Info.hklDUpper"></a>

#### hklDUpper

```python
def hklDUpper()
```

Upper d-spacing cutoff (angstrom).

<a id="NCrystal.Info.hklList"></a>

#### hklList

```python
def hklList()
```

Iterator over HKL info, yielding tuples in the format
(h,k,l,multiplicity,dspacing,fsquared)

<a id="NCrystal.Info.getBraggThreshold"></a>

#### getBraggThreshold

```python
def getBraggThreshold()
```

Get Bragg threshold in Aa (returns None if non-crystalline). This
method is meant as a fast way to access the Bragg threshold without
necessarily triggering a full initialisation of all HKL planes.

<a id="NCrystal.Info.dspacingFromHKL"></a>

#### dspacingFromHKL

```python
def dspacingFromHKL(h, k, l)
```

Convenience method, calculating the d-spacing of a given Miller
index. Calling this incurs the overhead of creating a reciprocal lattice
matrix from the structure info.

<a id="NCrystal.Info.DynamicInfo"></a>

## DynamicInfo Objects

```python
class DynamicInfo()
```

Class representing dynamic information (related to inelastic scattering)
about a given atom

<a id="NCrystal.Info.DynamicInfo.__init__"></a>

#### \_\_init\_\_

```python
def __init__(theinfoobj, fr, atomidx, tt, key)
```

internal usage only

<a id="NCrystal.Info.DynamicInfo.correspondingAtomInfo"></a>

#### correspondingAtomInfo

```python
def correspondingAtomInfo()
```

Get corresponding AtomInfo object from the same Info object. Returns None if Info object does not have AtomInfo available

<a id="NCrystal.Info.DynamicInfo.atomIndex"></a>

#### atomIndex

```python
@property
def atomIndex()
```

Index of atom on this material

<a id="NCrystal.Info.DynamicInfo.fraction"></a>

#### fraction

```python
@property
def fraction()
```

Atom fraction in material (all fractions must add up to unity)

<a id="NCrystal.Info.DynamicInfo.temperature"></a>

#### temperature

```python
@property
def temperature()
```

Material temperature (same value as on associated Info object)

<a id="NCrystal.Info.DynamicInfo.atomData"></a>

#### atomData

```python
@property
def atomData()
```

Return AtomData object with details about composition and relevant physics constants

<a id="NCrystal.Info.DI_Sterile"></a>

## DI\_Sterile Objects

```python
class DI_Sterile(DynamicInfo)
```

Class indicating atoms for which inelastic neutron scattering is absent
or disabled.

<a id="NCrystal.Info.DI_FreeGas"></a>

## DI\_FreeGas Objects

```python
class DI_FreeGas(DynamicInfo)
```

Class indicating atoms for which inelastic neutron scattering should be
modelled as scattering on a free gas.

<a id="NCrystal.Info.DI_ScatKnl"></a>

## DI\_ScatKnl Objects

```python
class DI_ScatKnl(DynamicInfo)
```

Base class indicating atoms for which inelastic neutron scattering will
be, directly or indirectly, described by a scattering kernel,
S(alpha,beta). This is an abstract class, and derived classes provide
actual access to the kernels.

<a id="NCrystal.Info.DI_ScatKnl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(theinfoobj, fr, atomidx, tt, key)
```

internal usage only

<a id="NCrystal.Info.DI_ScatKnlDirect"></a>

## DI\_ScatKnlDirect Objects

```python
class DI_ScatKnlDirect(DI_ScatKnl)
```

Pre-calculated scattering kernel which at most needs a (hidden) conversion to
S(alpha,beta) format before it is available.

<a id="NCrystal.Info.DI_ScatKnlDirect.loadKernel"></a>

#### loadKernel

```python
def loadKernel()
```

Prepares and returns the scattering kernel in S(alpha,beta) format

<a id="NCrystal.Info.DI_VDOS"></a>

## DI\_VDOS Objects

```python
class DI_VDOS(DI_ScatKnl)
```

Solid state material with a phonon spectrum in the form of a Vibrational
Density Of State (VDOS) parameterisation. This can be expanded into a
full scattering kernel. How luxurious this expansion will be is
controlled by an optional vdoslux parameter in the loadKernel call (must
be integer from 0 to 5)

<a id="NCrystal.Info.DI_VDOS.__init__"></a>

#### \_\_init\_\_

```python
def __init__(theinfoobj, fr, atomidx, tt, key)
```

internal usage only

<a id="NCrystal.Info.DI_VDOS.vdosData"></a>

#### vdosData

```python
def vdosData()
```

Access the VDOS as ([egrid_min,egrid_max],vdos_density)

<a id="NCrystal.Info.DI_VDOS.vdosOrigEgrid"></a>

#### vdosOrigEgrid

```python
def vdosOrigEgrid()
```

Access the original un-regularised VDOS energy grid

<a id="NCrystal.Info.DI_VDOS.vdosOrigDensity"></a>

#### vdosOrigDensity

```python
def vdosOrigDensity()
```

Access the original un-regularised VDOS energy grid

<a id="NCrystal.Info.DI_VDOS.vdos_egrid"></a>

#### vdos\_egrid

```python
@property
def vdos_egrid()
```

Access the VDOS energy grid as [egrid_min,egrid_max]

<a id="NCrystal.Info.DI_VDOS.vdos_egrid_expanded"></a>

#### vdos\_egrid\_expanded

```python
@property
def vdos_egrid_expanded()
```

Access the egrid expanded into all actual egrid points

<a id="NCrystal.Info.DI_VDOS.vdos_density"></a>

#### vdos\_density

```python
@property
def vdos_density()
```

Access the VDOS density array

<a id="NCrystal.Info.DI_VDOS.loadKernel"></a>

#### loadKernel

```python
def loadKernel(vdoslux=3)
```

Converts VDOS to S(alpha,beta) kernel with a luxury level given by the vdoslux parameter.

<a id="NCrystal.Info.DI_VDOS.analyseVDOS"></a>

#### analyseVDOS

```python
def analyseVDOS()
```

Same as running the global analyseVDOS function on the contained VDOS.

<a id="NCrystal.Info.DI_VDOSDebye"></a>

## DI\_VDOSDebye Objects

```python
class DI_VDOSDebye(DI_ScatKnl)
```

Similarly to DI_VDOS, but instead of using a phonon VDOS spectrum provided
externally, an idealised spectrum is used for lack of better
options. This spectrum is based on the Debye Model, in which the
spectrum rises quadratically with phonon energy below a cutoff value,
kT, where T is the Debye temperature

<a id="NCrystal.Info.DI_VDOSDebye.__init__"></a>

#### \_\_init\_\_

```python
def __init__(theinfoobj, fr, atomidx, tt, key)
```

internal usage only

<a id="NCrystal.Info.DI_VDOSDebye.vdosData"></a>

#### vdosData

```python
def vdosData()
```

Access the idealised VDOS as ([egrid_min,egrid_max],vdos_density)

<a id="NCrystal.Info.DI_VDOSDebye.debyeTemperature"></a>

#### debyeTemperature

```python
def debyeTemperature()
```

The Debye temperature of the atom

<a id="NCrystal.Info.DI_VDOSDebye.vdos_egrid"></a>

#### vdos\_egrid

```python
@property
def vdos_egrid()
```

Access the VDOS energy grid as [egrid_min,egrid_max]

<a id="NCrystal.Info.DI_VDOSDebye.vdos_egrid_expanded"></a>

#### vdos\_egrid\_expanded

```python
@property
def vdos_egrid_expanded()
```

Access the egrid expanded into all actual egrid points

<a id="NCrystal.Info.DI_VDOSDebye.vdos_density"></a>

#### vdos\_density

```python
@property
def vdos_density()
```

Access the VDOS density array

<a id="NCrystal.Info.DI_VDOSDebye.loadKernel"></a>

#### loadKernel

```python
def loadKernel(vdoslux=3)
```

Converts VDOS to S(alpha,beta) kernel with a luxury level given by the
vdoslux parameter, which is similar to the vdoslux parameter used
in DI_VDOS. Notice that the vdoslux parameter specified here on
DI_VDOSDebye will be reduced internally by 3 (but not less than
0), since the Debye model is anyway only a crude approximation
and it accordingly does not need the same level of precise
treatment as a full externally specified VDOS.

<a id="NCrystal.Info.hasDynamicInfo"></a>

#### hasDynamicInfo

```python
def hasDynamicInfo()
```

Whether or not dynamic information for each atom is present

<a id="NCrystal.Info.getDynamicInfoList"></a>

#### getDynamicInfoList

```python
def getDynamicInfoList()
```

Get list of DynamicInfo objects (if available). One for each atom.

<a id="NCrystal.Info.getAllCustomSections"></a>

#### getAllCustomSections

```python
def getAllCustomSections()
```

Custom information for which the core NCrystal code does not have any
specific treatment. This is usually intended for usage by developers adding new
experimental physics models.

<a id="NCrystal.Process"></a>

## Process Objects

```python
class Process(RCBase)
```

Base class for calculations of processes in materials.

Note that kinetic energies are in electronvolt and direction vectors are
tuples of 3 numbers.

<a id="NCrystal.Process.getCalcName"></a>

#### getCalcName

```python
def getCalcName()
```

Obsolete alias for getName

<a id="NCrystal.Process.getName"></a>

#### getName

```python
def getName()
```

Process name

<a id="NCrystal.Process.getUniqueID"></a>

#### getUniqueID

```python
def getUniqueID()
```

UID of underlying ProcImpl::Process object.

<a id="NCrystal.Process.domain"></a>

#### domain

```python
def domain()
```

Domain where process has non-vanishing cross section.

Returns the domain as (ekin_low,ekin_high). Outside this range of
neutron kinetic energy, the process can be assumed to have vanishing
cross sections. Thus, processes present at all energies will return
(0.0,infinity).

<a id="NCrystal.Process.isNonOriented"></a>

#### isNonOriented

```python
def isNonOriented()
```

opposite of isOriented()

<a id="NCrystal.Process.isOriented"></a>

#### isOriented

```python
def isOriented()
```

Check if process is oriented and results depend on the incident direction of the neutron

<a id="NCrystal.Process.crossSection"></a>

#### crossSection

```python
def crossSection(ekin, direction)
```

Access cross sections.

<a id="NCrystal.Process.crossSectionIsotropic"></a>

#### crossSectionIsotropic

```python
def crossSectionIsotropic(ekin, repeat=None)
```

Access cross sections (should not be called for oriented processes).

For efficiency it is possible to provide the ekin parameter as a numpy
array of numbers and get a corresponding array of cross sections
back. Likewise, the repeat parameter can be set to a positive number,
causing the ekin value(s) to be reused that many times and a numpy array
with results returned.

<a id="NCrystal.Process.xsect"></a>

#### xsect

```python
def xsect(ekin=None, direction=None, wl=None, repeat=None)
```

Convenience function which redirects calls to either crossSectionNonOriented
or crossSection depending on whether or not a direction is given. It can
also accept wavelengths instead of kinetic energies via the wl
parameter. The repeat parameter is currently only supported when
direction is not provided.

<a id="NCrystal.Process.getSummary"></a>

#### getSummary

```python
def getSummary(short=False)
```

By default access a high-level summary of the process in the form of a
dictionary holding various information which is also available on the
underlying C++ process object. If instead short==True, what is
instead returned is simply a short process label along with a list of
sub-components and their scales (if appropriate). Finally, if
short=='printable', the returned object will instead be a list of
strings suitable for a quick printout (each string is one line of
printout).

<a id="NCrystal.Process.dump"></a>

#### dump

```python
def dump(prefix='')
```

Print a quick high level summary of the process to stdout. What is printed is
in fact the lines resulting from a call to self.getSummary(short='printable'),
with an optional prefix prepended to each line.

<a id="NCrystal.Absorption"></a>

## Absorption Objects

```python
class Absorption(Process)
```

Base class for calculations of absorption in materials

<a id="NCrystal.Absorption.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfgstr)
```

create Absorption object based on cfg-string (same as using createAbsorption(cfgstr))

<a id="NCrystal.Absorption.clone"></a>

#### clone

```python
def clone()
```

Clone object. The clone will be using the same physics models and sharing any
read-only data with the original, but will be using its own private copy of any
mutable caches. All in all, this means that the objects are safe to use
concurrently in multi-threaded programming, as long as each thread gets
its own clone. Return value is the new Absorption object.

<a id="NCrystal.Scatter"></a>

## Scatter Objects

```python
class Scatter(Process)
```

Base class for calculations of scattering in materials.

Note that kinetic energies are in electronvolt and direction vectors are
tuples of 3 numbers.

<a id="NCrystal.Scatter.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfgstr)
```

create Scatter object based on cfg-string (same as using createScatter(cfgstr))

<a id="NCrystal.Scatter.clone"></a>

#### clone

```python
def clone(rng_stream_index=None, for_current_thread=False)
```

Clone object. The clone will be using the same physics models and sharing any
read-only data with the original, but will be using its own private copy
of any mutable caches and will get an independent RNG stream. All in
all, this means that the objects are safe to use concurrently in
multi-threaded programming, as long as each thread gets its own
clone. Return value is the new Scatter object.

If greater control over RNG streams are needed, it is optionally allowed
to either set rng_stream_index to a non-negative integral value, or set
for_current_thread=True.

If rng_stream_index is set, the resulting object will use a specific
rngstream index. All objects with the same indeed will share the same
RNG state, so a sensible strategy is to use the same index for all
scatter objects which are to be used in the same thread:

If setting for_current_thread=True, the resulting object will use a
specific rngstream which has been set aside for the current thread. Thus
this function can be called from a given work-thread, in order to get
thread-safe scatter handle, with all objects cloned within the same
thread sharing RNG state.

<a id="NCrystal.Scatter.sampleScatter"></a>

#### sampleScatter

```python
def sampleScatter(ekin, direction, repeat=None)
```

Randomly generate scatterings.

Assuming a scattering took place, generate final state of neutron based
on current kinetic energy and direction. Returns
tuple(ekin_final,direction_final) where direct_final is itself a tuple
(ux,uy,uz). The repeat parameter can be set to a positive number,
causing the scattering to be sampled that many times and numpy arrays
with results returned.

<a id="NCrystal.Scatter.sampleScatterIsotropic"></a>

#### sampleScatterIsotropic

```python
def sampleScatterIsotropic(ekin, repeat=None)
```

Randomly generate scatterings (should not be called for oriented processes).

Assuming a scattering took place, generate final state of
neutron. Returns tuple(ekin_final,mu) where mu is the cosine of the
scattering angle. For efficiency it is possible to provide the ekin
parameter as a numpy array of numbers and get corresponding arrays of
energies and mu back. Likewise, the repeat parameter can be
set to a positive number, causing the ekin value(s) to be reused that
many times and numpy arrays with results returned.

<a id="NCrystal.Scatter.generateScattering"></a>

#### generateScattering

```python
def generateScattering(ekin, direction, repeat=None)
```

WARNING: Deprecated method. Please use the sampleScatter method instead.

Randomly generate scatterings.

Assuming a scattering took place, generate energy transfer (delta_ekin)
and new neutron direction based on current kinetic energy and direction
and return tuple(new_direction,delta_ekin). The repeat parameter can be
set to a positive number, causing the scattering to be sampled that many
times and numpy arrays with results returned.

<a id="NCrystal.Scatter.generateScatteringNonOriented"></a>

#### generateScatteringNonOriented

```python
def generateScatteringNonOriented(ekin, repeat=None)
```

WARNING: Deprecated method. Please use the sampleScatterIsotropic method instead.

Randomly generate scatterings (should not be called for oriented processes).

Assuming a scattering took place, generate energy transfer (delta_ekin)
and scatter angle in radians and return tuple(scatter_angle,delta_ekin)
(this method should not be invoked on oriented processes).  For
efficiency it is possible to provide the ekin parameter as a numpy array
of numbers and get corresponding arrays of angles and energy transfers
back. Likewise, the repeat parameter can be set to a positive number,
causing the ekin value(s) to be reused that many times and numpy arrays
with results returned.

<a id="NCrystal.Scatter.scatter"></a>

#### scatter

```python
def scatter(ekin=None, direction=None, wl=None, repeat=None)
```

Convenience function which redirects calls to either
sampleScatterIsotropic or sampleScatter depending on whether
or not a direction is given. It can also accept wavelengths instead of
kinetic energies via the wl parameter.

<a id="NCrystal.Scatter.genscat"></a>

#### genscat

```python
def genscat(ekin=None, direction=None, wl=None, repeat=None)
```

WARNING: Deprecated method. Please use the "scatter" method instead.

Convenience function which redirects calls to either
generateScatteringNonOriented or generateScattering depending on whether
or not a direction is given. It can also accept wavelengths instead of
kinetic energies via the wl parameter.

<a id="NCrystal.Scatter.rngSupportsStateManipulation"></a>

#### rngSupportsStateManipulation

```python
def rngSupportsStateManipulation()
```

Query whether associated RNG stream supports state manipulation

<a id="NCrystal.Scatter.getRNGState"></a>

#### getRNGState

```python
def getRNGState()
```

Get current RNG state (as printable hex-string with RNG type info
embedded). This function returns None if RNG stream does not support
state manipulation

<a id="NCrystal.Scatter.setRNGState"></a>

#### setRNGState

```python
def setRNGState(state)
```

Set current RNG state.

Note that setting the rng state will affect all objects sharing the
RNG stream with the given scatter object (and those subsequently cloned
from any of those).

Note that if the provided state originates in (the current version
of) NCrystal's builtin RNG algorithm, it can always be used here,
even if the current RNG uses a different algorithm (it will simply be
replaced). Otherwise, a mismatch of RNG stream algorithms will result
in an error.

<a id="NCrystal.createInfo"></a>

#### createInfo

```python
def createInfo(cfgstr)
```

Construct Info object based on provided configuration (using available factories)

<a id="NCrystal.createScatter"></a>

#### createScatter

```python
def createScatter(cfgstr)
```

Construct Scatter object based on provided configuration (using available factories)

<a id="NCrystal.createScatterIndependentRNG"></a>

#### createScatterIndependentRNG

```python
def createScatterIndependentRNG(cfgstr, seed=0)
```

Construct Scatter object based on provided configuration (using available
factories) and with its own independent RNG stream (using the builtin RNG
generator and the provided seed)

<a id="NCrystal.createAbsorption"></a>

#### createAbsorption

```python
def createAbsorption(cfgstr)
```

Construct Absorption object based on provided configuration (using available factories)

<a id="NCrystal.directMultiCreate"></a>

#### directMultiCreate

```python
def directMultiCreate(data, cfg_params='', *, dtype='', doInfo=True, doScatter=True, doAbsorption=True)
```

Convenience function which creates Info, Scatter, and Absorption objects
directly from a data string rather than an on-disk or in-memory
file. Such usage obviously precludes proper caching behind the scenes,
and is intended for scenarios where the same data should not be used
repeatedly.

<a id="NCrystal.registerInMemoryFileData"></a>

#### registerInMemoryFileData

```python
def registerInMemoryFileData(virtual_filename, data)
```

Register in-memory file data. This needs a "filename" and the content of this
virtual file. After registering such in-memory "files", they can be used
as file names in cfg strings or MatCfg objects. Registering the same
filename more than once, will simply override the content.

As a special case data can specified as "ondisk://<path>",
which will instead create a virtual alias for an on-disk file.

<a id="NCrystal.wl2ekin"></a>

#### wl2ekin

```python
def wl2ekin(wl)
```

Convert neutron wavelength in Angstrom to kinetic energy in electronvolt

<a id="NCrystal.ekin2wl"></a>

#### ekin2wl

```python
def ekin2wl(ekin)
```

Convert neutron kinetic energy in electronvolt to wavelength in Angstrom

<a id="NCrystal.ekin2ksq"></a>

#### ekin2ksq

```python
def ekin2ksq(ekin)
```

Convert neutron kinetic energy in electronvolt to squared wavenumber (k^2) in 1/Angstrom^2

<a id="NCrystal.wl2k"></a>

#### wl2k

```python
def wl2k(wl)
```

Convert neutron wavelength in Angstrom to wavenumber (k) in 1/Angstrom. This is simply k=2pi/wl

<a id="NCrystal.wl2ksq"></a>

#### wl2ksq

```python
def wl2ksq(wl)
```

Convert neutron wavelength in Angstrom to wavenumber (k^2) in 1/Angstrom^2. This is simply k^2=(2pi/wl)^2

<a id="NCrystal.clearCaches"></a>

#### clearCaches

```python
def clearCaches()
```

Clear various caches

<a id="NCrystal.clearInfoCaches"></a>

#### clearInfoCaches

```python
def clearInfoCaches()
```

Deprecated. Does the same as clearCaches()

<a id="NCrystal.disableCaching"></a>

#### disableCaching

```python
def disableCaching()
```

Disable caching of Info objects in factory infrastructure

<a id="NCrystal.enableCaching"></a>

#### enableCaching

```python
def enableCaching()
```

Enable caching of Info objects in factory infrastructure

<a id="NCrystal.hasFactory"></a>

#### hasFactory

```python
def hasFactory(name)
```

Check if a factory of a given name exists

<a id="NCrystal.formatVectorForNCMAT"></a>

#### formatVectorForNCMAT

```python
def formatVectorForNCMAT(name, values)
```

Utility function for help in python scripts composing .ncmat files,
transforming an array of of values into a properly formatted text string,
with word-wrapping, usage of <val>r<n> syntax, etc. Returns list of lines
(strings) for .ncmat files.

<a id="NCrystal.setDefaultRandomGenerator"></a>

#### setDefaultRandomGenerator

```python
def setDefaultRandomGenerator(rg, keepalive=True)
```

Set the default random generator.

Note that this can only changes the random generator for those processes not
already created.

To ensure Python does not clean up the passed function object prematurely,
the NCrystal python module will keep a reference to it eternally. To avoid
this, call with keepalive=False. But in that case the caller is responsible
for keeping a reference to the object for as long as NCrystal might use it
to generate random numbers.

<a id="NCrystal.atomDB"></a>

#### atomDB

```python
def atomDB(Z, A=None, throwOnErrors=True)
```

Access internal database with data for isotopes and natural elements.

If A is provided, both A and Z must be integers, thus defining a specific isotope.

If Z is an integer and A is 0 or None, the corresponding natural element is provided.

Finally, the function can be called with a string identifying either natural
elements or isotopes: atomDB("Al"), atomDB("He3"), ...

In all cases, in case of errors or missing entries in the database, either
an NCBadInput exception is thrown (throwOnErrors==True) or None is
returned (when throwOnErrors==False).

<a id="NCrystal.iterateAtomDB"></a>

#### iterateAtomDB

```python
def iterateAtomDB(objects=True)
```

Iterate over all entries in the internal database with data for isotopes and
natural elements. If objects=True, AtomData objects are returned. If
objects=False, (Z,A) values are returned (A=0 indicates a natural
element).

<a id="NCrystal.FileListEntry"></a>

## FileListEntry Objects

```python
class FileListEntry()
```

Entry in list returned by browseFiles.

<a id="NCrystal.FileListEntry.name"></a>

#### name

```python
@property
def name()
```

The (possibly virtual) filename needed to select this entry

<a id="NCrystal.FileListEntry.source"></a>

#### source

```python
@property
def source()
```

Description (such as the parent directory in case of on-disk files)

<a id="NCrystal.FileListEntry.factName"></a>

#### factName

```python
@property
def factName()
```

Name of the factory delivering entry.

<a id="NCrystal.FileListEntry.priority"></a>

#### priority

```python
@property
def priority()
```

The priority value of the entry (important in case multiple factories
delivers content with the the same name). Can be 'Unable',
'OnlyOnExplicitRequest' or an integer priority value (entries with
higher values will be preferred).

<a id="NCrystal.FileListEntry.fullKey"></a>

#### fullKey

```python
@property
def fullKey()
```

The string '%s::%s'%(self.factName,self.name), which can be used to
explicitly request this entry without interference from similarly
named entries in other factories.

<a id="NCrystal.browseFiles"></a>

#### browseFiles

```python
def browseFiles(dump=False, factory=None)
```

Browse list of available input files (virtual or on-disk). The list is not
guaranteed to be exhaustive, but will usually include all files in
supported files in the most obvious locations (the NCrystal data
directory and other directories of the standard search path, the current
working directory, virtual files embedded in the NCrystal library or
registered dynamically.

Returns a list of FileListEntry objects. If the dump flag is set to True,
the list will also be printed to stdout in a human readable form.

Setting factory parameter will only return / print entries from the
factory of that name.

<a id="NCrystal.TextData"></a>

## TextData Objects

```python
class TextData()
```

Text data accessible line by line, with associated meta-data. This always
include a UID (useful for comparison and downstream caching purposes) and
the data type (e.g. "ncmat"). Optionally available is the last known
on-disk path to a file with the same content, which might be useful in
case the data needs to be passed to 3rd party software which can only
work with physical files.

Text data objects are easily line-iterable, easily providing lines
(without newline characters): for( auto& line : mytextdata ) {...}.  Of
course, the raw underlying data buffer can also be accessed if needed.

The raw data must be ASCII or UTF-8 text, with line endings \\n=CR=0x0A
(Unix) or \\r\\n=LF+CR=0x0D0A (Windows/DOS). Other encodings might work
only if 0x00, 0x0A, 0x0D bytes do not occur in them outside of line
endings.

Notice that ancient pre-OSX Mac line-endings \\r=LF=0x0D are not
supported, and iterators will actually throw an error upon encountering
them. This is done on purpose, since files with \\r on unix might hide
content when inspected in a terminal can be either confusing, a potential
security issue, or both.

<a id="NCrystal.TextData.__init__"></a>

#### \_\_init\_\_

```python
def __init__(name)
```

create TextData object based on string (same as using createTextData(name))

<a id="NCrystal.TextData.uid"></a>

#### uid

```python
@property
def uid()
```

Unique identifier. Objects only have identical UID if all contents and
metadata are identical.

<a id="NCrystal.TextData.dataType"></a>

#### dataType

```python
@property
def dataType()
```

Data type ("ncmat", "nxs", ...).

<a id="NCrystal.TextData.description"></a>

#### description

```python
@property
def description()
```

Short description. This might for instance be a filename.

<a id="NCrystal.TextData.rawData"></a>

#### rawData

```python
@property
def rawData()
```

Raw access to underlying data.

<a id="NCrystal.TextData.lastKnownOnDiskLocation"></a>

#### lastKnownOnDiskLocation

```python
@property
def lastKnownOnDiskLocation()
```

Last known on-disk location (returns None if unavailable). Note that there
is no guarantee against the file having been removed or modified since the
TextData object was created.

<a id="NCrystal.TextData.__iter__"></a>

#### \_\_iter\_\_

```python
def __iter__()
```

Line-iteration, yielding lines without terminating newline characters

<a id="NCrystal.createTextData"></a>

#### createTextData

```python
def createTextData(name)
```

creates TextData objects based on requested name

<a id="NCrystal.getFileContents"></a>

#### getFileContents

```python
def getFileContents(name)
```

OBSOLETE FUNCTION: Use createTextData(..).rawData instead.

<a id="NCrystal.addCustomSearchDirectory"></a>

#### addCustomSearchDirectory

```python
def addCustomSearchDirectory(dirpath)
```

Register custom directories to be monitored for data files.

<a id="NCrystal.removeCustomSearchDirectories"></a>

#### removeCustomSearchDirectories

```python
def removeCustomSearchDirectories()
```

Remove all search directories added with addCustomSearchDirectory.

<a id="NCrystal.removeAllDataSources"></a>

#### removeAllDataSources

```python
def removeAllDataSources()
```

Disable all standard data sources, remove all TextData factories as well,
clear all registered virtual files and custom search directories. Finish
by calling global clearCaches function ("Ripley: I say we take off and
nuke the entire site from orbit. It's the only way to be sure.").

<a id="NCrystal.enableAbsolutePaths"></a>

#### enableAbsolutePaths

```python
def enableAbsolutePaths(enable=True)
```

Whether or not absolute file paths are allowed.

<a id="NCrystal.enableRelativePaths"></a>

#### enableRelativePaths

```python
def enableRelativePaths(enable=True)
```

Whether or not paths relative to current working directory are allowed.

<a id="NCrystal.enableStandardSearchPath"></a>

#### enableStandardSearchPath

```python
def enableStandardSearchPath(enable=True)
```

Whether or not the standard search path should be searched. This standard
search path is is by default searched *after* the standard data library,
and is built by concatenating entries in the NCRYSTAL_DATA_PATH
environment variables with entries in the compile time definition of the
same name (in that order). Note that by default the standard search path
is searched *after* the standard data library.

<a id="NCrystal.enableStandardDataLibrary"></a>

#### enableStandardDataLibrary

```python
def enableStandardDataLibrary(enable=True, dirpath_override=None)
```

Whether or not the standard data library shipped with NCrystal should be
searched.

Unless NCrystal is configured to have the standard data library embedded
into the binary at compilation time, the location (directory path) of the
standard data library is taken from the NCRYSTAL_DATADIR environment
variable. If the environment variable is not set, the location is taken
from the compile time definition of the same name. If neither is set, and
data was not embedded at compilation time, the standard data library will
be disabled by default and the location must be provided before it can be
enabled. In all cases, the location can be overridden if explicitly
provided by the user as the second parameter to this function.

<a id="NCrystal.browsePlugins"></a>

#### browsePlugins

```python
def browsePlugins(dump=False)
```

Return list of plugins [(pluginname,filename,plugintype),...].

If the dump flag is set to True, the list will not be returned. Instead it
will be printed to stdout.

<a id="NCrystal.debyeIsotropicMSD"></a>

#### debyeIsotropicMSD

```python
def debyeIsotropicMSD(*, debye_temperature, temperature, mass)
```

Estimate (isotropic, harmonic) atomic mean-squared-displacement using the
Debye Model (eq. 11+12 in R.J. Glauber, Phys. Rev. Vol98 num 6,
1955). Unit of returned MSD value is Aa^2. Input temperatures should be
in Kelvin, and input atomic mass should be in amu.

<a id="NCrystal.debyeTempFromIsotropicMSD"></a>

#### debyeTempFromIsotropicMSD

```python
def debyeTempFromIsotropicMSD(*, msd, temperature, mass)
```

The inverse of debyeIsotropicMSD (implemented via root-finding), allowing to
get the Debye temperature which will give rise to a given
mean-squared-displacement.

<a id="NCrystal.analyseVDOS"></a>

#### analyseVDOS

```python
def analyseVDOS(emin, emax, density, temperature, atom_mass_amu)
```

Analyse VDOS curve to extract mean-squared-displacements, Debye temperature,
effective temperature, gamma0 and integral. Input VDOS must be defined via
an array of density values, over an equidistant energy grid over [emin,emax]
(in eV). Additionally, it is required that emin>0, and a parabolic trend
towards (0,0) will be assumed for energies in [0,emin]. Units are kelvin and
eV where appropriate.

<a id="NCrystal.normaliseCfg"></a>

#### normaliseCfg

```python
def normaliseCfg(cfgstr)
```

Returns normalised version of cfgstr. This is done behind the scenes by
loading the specified cfg-string into a C++ MatCfg object and then
re-encoding it as a string.

<a id="NCrystal.decodeCfg"></a>

#### decodeCfg

```python
def decodeCfg(cfgstr, *, asJSONStr=False)
```

Decodes cfg-string and returns as Python data structure (a dictionary). The
format of this data structure should be mostly self-evident by
inspection, and is not guaranteed to stay the same across NCrystal
versions. If asJSONStr=true, the data structure will be returned as a
JSON-encoded string, instead of a Python dictionary.

<a id="NCrystal.generateCfgStrDoc"></a>

#### generateCfgStrDoc

```python
def generateCfgStrDoc(mode="print")
```

Generates documentation about the available cfg-str variables. Mode can
either be 'print' (print detailed explanation to stdout), 'txt_full' (return
detailed explanations as string), 'txt_short' (return short explanations as
string), 'json' (return json-encoded string), or 'python' (return python
data structures).

<a id="NCrystal.test"></a>

#### test

```python
def test()
```

Quick test that NCrystal works as expected in the current installation.

