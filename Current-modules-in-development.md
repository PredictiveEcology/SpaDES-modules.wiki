**To install one of these modules on your local machine, use the GitHub account and repository name together**

```r
# Choose module and choose what folder to install it in. You will have to remember this folder.
# Choice 1 -- Normal Install
# This is easier for people who do not use git yet
# Get the function "getModule"
source("https://raw.githubusercontent.com/PredictiveEcology/SpaDES-modules/master/R/SpaDES_Helpers.R")
getModule('PredictiveEcology/Biomass_core', modulePath = ".") 

# Choice 2 -- Git Install
# This has the advantage that your source code will be linked to the main source code
# Use git command line or your favorite Git client and fork/clone it with:
git clone git@github.com:PredictiveEcology/Biomass_core
```

**NOTE:** some of these are not yet publicly available. Please write to the contact person to gain access. 

The `getModule` function above will work if you have a [GitHub Personal Access Token](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token) that gives your user access to the private repository.

### Species at risk / conservation

#### Birds

- boreal songbirds (Tati Micheletti - private)
- waterfowl (Tati Micheletti - private -- Will be available in a couple of weeks)

#### Caribou

##### Environment and Climate Change Canada

_Glenn Sutherland, Eliot McIntire_

- [ECCC_CaribouPM](https://github.com/eliotmcintire/ECCC_CaribouPM) (private)
- [ECCC_ScenarioBuilder](https://github.com/eliotmcintire/ECCC_ScenarioBuilder) (private)
- [ECCC_CaribouPopnProjection](https://github.com/eliotmcintire/ECCC_CaribouPopnProjection) (private)
- [ECCC_CaribouPopnPredictors](https://github.com/eliotmcintire/ECCC_CaribouPopnPredictors) (private)

- CaribouRSF (private)
- CaribouTEK (private)

#### Multispecies management

- hotspot (conservation priorities) (Tati Micheletti - private)
- species diversity (Tati Micheletti - private)
- species trends (Tati Micheletti - private)

### Vegetation Dynamics

#### LandR Biomass (Biomass Succession Vegetation Model)

A derivative of LANDIS-II Biomass Succession v2.

_Eliot McIntire, Yong Luo, Ceres Barros, Alex Chubaty, Ian Eddy, Tati Micheletti_

- [Biomass_borealDataPrep](https://github.com/PredictiveEcology/Biomass_borealDataPrep)
- [Biomass_core](https://github.com/PredictiveEcology/Biomass_core)
- [Biomass_regeneration](https://github.com/eliotmcintire/Biomass_regeneration)
- [Biomass_speciesData](https://github.com/PredictiveEcology/Biomass_speciesData)
- [Biomass_speciesParameters](https://github.com/PredictiveEcology/Biomass_speciesParameters)
- [Biomass_validationKNN ](https://github.com/PredictiveEcology/Biomass_validationKNN) (_Ceres Barros_)

#### forestSuccessionFireSense

- [forestSuccessionFireSense](https://github.com/eliotmcintire/McIntire-lab/tree/master/modulesPrivate/forestSuccessionFireSense)

### Harvesting

- [Wood Supply Simulation System](https://github.com/gparadis/ws3) and [spades_ws3](https://github.com/gparadis/spades_ws3) (Greg Paradis)

### Fire

#### `fireSense`

_Jean Marchal, Eliot McIntire, Steve Cumming, Ian Eddy, Tati Micheletti, Ceres Barros, Alex Chubaty_

- [Boreal_FireSenseDataPrep](https://github.com/achubaty/Boreal_FireSenseDataPrep)
- [fireSense_dataPrepFit](https://github.com/PredictiveEcology/fireSense_dataPrepFit)
- [fireSense](https://github.com/PredictiveEcology/fireSense)
- [fireSense_EscapeFit](https://github.com/PredictiveEcology/fireSense_EscapeFit)
- [fireSense_EscapePredict](https://github.com/PredictiveEcology/fireSense_EscapePredict)
- [fireSense_SizeFit](https://github.com/eliotmcintire/PredictiveEcology/fireSense_SizeFit)
- [fireSense_SizePredict](https://github.com/PredictiveEcology/fireSense_SizePredict)
- [fireSense_SpreadFit](https://github.com/PredictiveEcology/fireSense_SpreadFit)
- [fireSense_SpreadPredict](https://github.com/PredictiveEcology/fireSense_SpreadPredict)
- [fireSense_FrequencyFit](https://github.com/eliotmcintire/McIntire-lab/tree/fireSense/modulesPrivate/fireSense_FrequencyFit)
- [fireSense_FrequencyPredict](https://github.com/eliotmcintire/McIntire-lab/tree/fireSense/modulesPrivate/fireSense_FrequencyPredict)

#### Steve Cumming Fire Models (SCFM)

_Steve Cumming, Eliot McIntire, Ian Eddy_

- [ageModule](https://github.com/PredictiveEcology/scfm/tree/master/modules/ageModule)
- [scfmDriver](https://github.com/PredictiveEcology/scfm/tree/master/modules/scfmDriver)
- [scfmEscape](https://github.com/PredictiveEcology/scfm/tree/master/modules/scfmEscape)
- [scfmIgnition](https://github.com/PredictiveEcology/scfm/tree/master/modules/scfmIginition)
- [scfmLandcoverInit](https://github.com/PredictiveEcology/scfm/tree/master/modules/scfmLandcoverInit)
- [scfmRegime](https://github.com/PredictiveEcology/scfm/tree/master/modules/scfmRegime)
- [scfmSpread](https://github.com/PredictiveEcology/scfm/tree/master/modules/scfmSpread)

#### Other fire modules
- [Biomass_regenerationPM](https://github.com/eliotmcintire/Biomass_regenerationPM)
- [Biomass_fireProperties](https://github.com/PredictiveEcology/Biomass_fireProperties) (_Ceres Barros_)
- [Biomass_fuels](https://github.com/PredictiveEcology/Biomass_fuels) (_Ceres Barros_)
- [Biomass_fuelsPFG](https://github.com/PredictiveEcology/Biomass_fuelsPFG) (_Ceres Barros_)
- fireSeverity
- [LandMine](https://github.com/PredictiveEcology/LandMine) (_Eliot McIntire, Dave Andison_)

### LandWeb

_Alex Chubaty, Eliot McIntire_

Main project repo: [LandWeb](https://github.com/PredictiveEcology/LandWeb/)

- [LandWeb_preamble](https://github.com/fRI-Research/LandWeb_preamble)
- [LandWeb_output](https://github.com/fRI-Research/LandWeb_output)

LandWeb also uses [Biomass_speciesData](https://github.com/PredictiveEcology/Biomass_speciesData), [Biomass_core](https://github.com/PredictiveEcology/Biomass_core), [Biomass_borealDataPrep](https://github.com/PredictiveEcology/Biomass_borealDataPrep), [Biomass_regeneration](https://github.com/PredictiveEcology/Biomass_regeneration), [LandMine](https://github.com/PredictiveEcology/LandMine) and [timeSinceFire](https://github.com/fRI-Research/timeSinceFire).

### Insect disturbance

#### Mountain pine beetle (`LandR_MPB`)

_Alex Chubaty, Eliot McIntire, Barry Cooke_

Mountain Pine Beetle Red Top Model, which evaluates short-run potential for MPB establishment, eruption, and spread.

- [mpbClimateData](https://github.com/achubaty/mpbClimateData)
- [mpbManagement](https://github.com/achubaty/mpbManagement)
- [mpbMassAttacksData](https://github.com/achubaty/mpbMassAttacksData)
- [mpbPine](https://github.com/achubaty/mpbPine)
- [mpbRandomLandscapes](https://github.com/achubaty/mpbRandomLandscapes)
- [mpbRedTopSpread](https://github.com/achubaty/mpbRedTopSpread)

#### Spruce Budworm ("TriSect")

_Louis-Etienne Robert, Barry Cooke_

- [Disperse](https://github.com/louisRobert/TriSect_Disperse)
- [Impact](https://github.com/louisRobert/TriSect_Impact)
- [InsectInit](https://github.com/louisRobert/TriSect_InsectInit)
- [InsectOutput](https://github.com/louisRobert/TriSect_InsectOutput)
- [RecruitAndDefoliate](https://github.com/louisRobert/TriSect_RecruitAndDefoliate)
- [ReproMods](https://github.com/louisRobert/TriSect_ReproMods)
- [SpringInsect](https://github.com/louisRobert/TriSect_SpringInsect)
- [SpringPredator](https://github.com/louisRobert/TriSect_SpringPredator)

### Carbon 

_Celine Boisvenue, Scott Morken, Ian Eddy, Alex Chubaty_

- [CBM_core](https://github.com/PredictiveEcology/CBM_core) (private)
- [CBM_dataPrep_SK](https://github.com/PredictiveEcology/CBM_dataPrep_SK) (private)
- [CBM_dataPrep_RIA](https://github.com/PredictiveEcology/CBM_dataPrep_RIA) (private)
- [CBM_defaults](https://github.com/PredictiveEcology/CBM_defaults) (private)
- [CBM_vol2biomass](https://github.com/PredictiveEcology/CBM_dataPrep_SK) (private)

### Anthropogenic disturbances

- development (private)

### Invasive species

forest invasive alien species (Valentin Lafond)

- [invasion](https://github.com/valentinelafond/invasion)
- [mitigation](https://github.com/valentinelafond/mitigation)
- [valuation](https://github.com/valentinelafond/valuation)

### Unclassified 

- [canDEM](https://github.com/achubaty/canDEM) (Alex Chubaty - private)
- [canWind](https://github.com/achubaty/canWind) (Alex Chubaty - private)
- [timeSinceFire](https://github.com/fRI-Research/timeSinceFire) ## could be generalized as 'time since disturbance'
