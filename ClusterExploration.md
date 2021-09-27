
This extension allows to inspect clustering/classification outputs in image and linked embedding space.

## Installation

### For End Users
Download latest [release](https://github.com/labsyspharm/minerva_analysis/releases) and execute it. This will start a local server on your machine.
Open the browser and navigate to: http://mts-lsp-l06208:8000/

### For Developers
1. Clone locally from Github: `git clone -b gating git@github.com:labsyspharm/minerva_anaysis.git`
    + or, switch to branch: `git switch embedding`
2. Run from [readme.md](https://github.com/labsyspharm/minerva_anaysis) (no new env updates)


## Data:
The main CSV file should include a column for cell type or cluster membership as int and x and y position data for the projection/embedding.
An additional cell type CSV file can hold more precise information about the cluster (names, etc.) 

## Tips:
* Hold shift to lasso select from either of the two spaces and drag.
* Click on the colored square in the legend to select all cells of that type in both spaces
* Nuclei Mask is better than cell mask as it obscures less.