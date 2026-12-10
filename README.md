# Land Use Scanner Suriname

A land use model of Suriname, made with the Land Use Scanner in GeoDMS. It allocates the land use of 2025 on a grid of 250 m, starting from the land use map of 2010, for two scenarios: `high_population` and `high_population_new_infrastructure`, which adds a proposed road and land cleared for mining. The model was first built for policy work in Suriname and is now used for teaching, next to the [Land Use Scanner demo](https://github.com/ObjectVision/LandUseModelling/wiki/Land-Use-Scanner---demo-version) of the Netherlands. The method is described on the [LandUseModelling wiki](https://github.com/ObjectVision/LandUseModelling/wiki).

## Get it running

1. Install GeoDMS 17.1 or later, as described in [Module 0 of the GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0,-Install-GeoDMS-GUI-and-setup-a-configuration).
2. [Download the model as a zip file](https://github.com/ObjectVision/LUS_Suriname/archive/refs/heads/main.zip) and unzip it in a project folder, such as `D:\prj\LUS_Suriname`. All data is in the folder `data`.
3. Open `cfg/demo.dms` in the GeoDMS GUI.
4. In the TreeView, go to `Simulations/high_population/Results/Discrete/LandUse` and open the map `Model`. The model calculates what it needs and shows the land use per cell in 2025.

The continuous allocation gives per cell the hectares of each land use type, in `Results/Continuous/LandUse/Endogenous`. Its map `Predominant` shows only the type with the largest share in each cell. Types that spread thinly over many cells, such as builtup and small-scale agriculture, therefore hardly show on that map, although their total area meets the claim.

## What is in it

| Item | In the model |
|---|---|
| Area and grid | Suriname, in a grid of 250 m |
| Period | From 2010, the year of the land use map, to 2025 |
| Allocation | Continuous and discrete, both available for every scenario |
| Land use types allocated by the model | Agricultural scattered, builtup, agricultural large-scale, agricultural small-scale, agricultural wet, forest, swamp and savanna forest, open area |
| Land use types read from a map | Water and foreign territory |
| Suitability factors | Current land use, neighbourhood, accessibility, physical factors (slope, elevation, soil), materials (gold, bauxite, timber) and protected areas |
| Scenarios | `high_population` and `high_population_new_infrastructure` |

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
