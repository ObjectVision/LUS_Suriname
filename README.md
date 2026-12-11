# Land Use Scanner Suriname

A land use model of Suriname, made with the Land Use Scanner in GeoDMS. It allocates the land use of 2050 on a grid of 250 m, starting from the land use of 2023, for two scenarios: `high_population` and `high_population_new_infrastructure`, which adds a proposed road and land cleared for mining. The model was first built for policy work in Suriname and is now used for teaching, next to the [Land Use Scanner demo](https://github.com/ObjectVision/LandUseModelling/wiki/Land-Use-Scanner---demo-version) of the Netherlands. The method is described on the [LandUseModelling wiki](https://github.com/ObjectVision/LandUseModelling/wiki).

## Get it running

1. Install GeoDMS 17.1 or later, as described in [Module 0 of the GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0,-Install-GeoDMS-GUI-and-setup-a-configuration).
2. [Download the model as a zip file](https://github.com/ObjectVision/LUS_Suriname/archive/refs/heads/main.zip) and unzip it in a project folder, such as `D:\prj\LUS_Suriname`. All data is in the folder `data`.
3. Open `cfg/demo.dms` in the GeoDMS GUI.
4. In the TreeView, go to `Simulations/high_population/Results/Discrete/LandUse` and open the map `Model`. The model calculates what it needs and shows the land use per cell in 2050.

The model comes with an empty set of suitability weights: every weight is 0 except that of the current land use of each type. This is the starting point of the assignment, in which students choose the weights themselves. With the empty set many cells have the same suitability, for instance all cells of shifting cultivation, and where the model has to choose between them the map can show straight lines; they disappear once other factors get a weight.

The continuous allocation gives per cell the hectares of each land use type, in `Results/Continuous/LandUse/Endogenous`. Its map `Predominant` shows only the type with the largest share in each cell. Types that spread thinly over many cells, such as builtup and small-scale agriculture, therefore hardly show on that map, although their total area meets the claim.

## What is in it

| Item | In the model |
|---|---|
| Area and grid | Suriname, in a grid of 250 m |
| Period | From 2023, the year of the land use map, to 2050 |
| Allocation | Continuous and discrete, both available for every scenario |
| Land use types allocated by the model | Agricultural scattered, builtup, agricultural large-scale, agricultural small-scale, agricultural wet, forest, swamp and savanna forest, open area |
| Land use types read from a map | Water and foreign territory |
| Suitability factors | Current land use; neighbourhood, including recent forest loss and built-up share; accessibility, including seaports, ferry terminals and population within 10 km; physical factors (slope, elevation, soil type, clay, sand, pH, organic carbon, flood depth, surface water); materials (gold, bauxite, timber, mining scars); and protected areas. All weights are 0 except that of the current land use of the type itself, so that a student starts from an empty set |
| Scenarios | `high_population` and `high_population_new_infrastructure` |

## Data

The land use of 2023 is the map of 2010 updated with the change that the Esri land cover map of 2023 and the mining scars of Amazon Mining Watch show; how is described in `Present/LandUse/preparation/landcover_2023`. The maps added in 2026 are made by `cfg/prepare_data.dms` from global sources, clipped to the model grid. `data/SOURCES.md` lists each source with its licence and the attribution it asks for. Running `prepare_data.dms` needs GeoDMS 20.31 or later and the original downloads; the model itself runs on GeoDMS 17.1 or later.

## Settings

The settings are in `cfg/demo.dms`, in the container `ModelParameters/Advanced`: the start and model year, the number of balancing iterations, the overrelaxation factor, the convergence criterion and the scaling parameter `BetaFactor` of the continuous allocation, and the margin of the residual claims in the discrete allocation.

The other things to change are:

- The suitability weights per scenario and land use type, in `cfg/demo/ScenarioComponents/high_population.dms` and `high_population_new_infrastructure.dms`.
- The population and the parameters from which the claims are derived, in `data/Demand/LUS_Suriname_claims.xlsx`. The sheet Explanation describes each column.

## Where things are

| Container | What it holds |
|---|---|
| `Present` | Current land use, reference maps, physical factors, materials, accessibility, policy and distance decay maps |
| `ScenarioComponents/Suitability` | The suitability maps per scenario and land use type |
| `ScenarioComponents/ClaimSets` | The claims per scenario, derived from the Excel file |
| `Simulations/<scenario>/Results/Continuous` | The result of the continuous allocation, with the predominant land use per cell |
| `Simulations/<scenario>/Results/Discrete` | The result of the discrete allocation |
| `Simulations/<scenario>/Results/Evaluation` | Realisation of the claims, change maps and difference maps between the scenarios |
| `Final_Results` | The land use maps of both allocations for both scenarios; hidden unless the GUI shows hidden items |

## License

The configuration is licensed under the GNU GPL v3; this license does not cover the maps and other data in `data`.
