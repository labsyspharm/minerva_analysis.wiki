Gating is an extension for 'minerva_analysis' that enables filtering of selected image channels based on the channel's intensity value range. Users can visualize the subset of segmented cells that are selected based on the channel filters and export the list to a csv file.

![image1](https://user-images.githubusercontent.com/51902642/140000896-ecf6bf2f-ce60-454e-a182-f5ce51f54d77.png)

## Installation

### For End Users
Download latest [release](https://github.com/labsyspharm/minerva_analysis/releases) and execute it. This will start a local server on your machine.
Open the browser and navigate to: http://mts-lsp-l06208:8000/

### For Developers
1. Clone locally from Github: `git clone -b gating git@github.com:labsyspharm/minerva_analysis.git`
    + or, switch to branch: `git switch gating`
2. Run from [readme.md](https://github.com/labsyspharm/minerva_analysis) (no new env updates)

## Functionality

### *Channel Viewer*

Select channels for viewing under 'Channels' and use the slider to adjust contrast. Click on 'auto' for auto-contrasting using a Gaussian Mixture Model with 3 components (displayed above the slider with the pixel-level distribution).

![image2](https://user-images.githubusercontent.com/51902642/140001002-4cd867d6-8158-4e34-b17f-bade969a4e22.png)

![vlc-record-2021-11-02-22h26m32s-Screen Recording 2021-11-02 at 10 20 28 PM mov-](https://user-images.githubusercontent.com/51902642/140002288-db025795-59cb-4073-b89a-426126d2859d.gif)

### *Channel Gating*

Select channels for gating under 'CSV Gating' and use the slider to filter segmented cells by intensity range. Click on 'auto' for auto-gating using a Gaussian Mixture Model with 2 components (displayed above the slider with the cell-level distribution).

![Screen Shot 2021-04-15 at 10 05 58 PM](https://user-images.githubusercontent.com/51902642/114962930-a5fbd000-9e39-11eb-886d-3e3d2004a2b6.png)

**Viewing channels for DNA1 (blue) and CD7 (red). Gating for cells with high intensity in CD7 channel.**

### *Multiple Channels*

Up to 3 channels can be used for gating segmented cells. Click 'Centroids (OR-mode)' to visualize the cells that are selected for each channel gate.

![Screen Shot 2021-04-15 at 10 06 29 PM](https://user-images.githubusercontent.com/51902642/114963104-fffc9580-9e39-11eb-85ba-dabc027c9071.png)

**Viewing and gating DNA1 (blue) and CD7 (red) channels. Centroids indicate selected cells for each channel.**

### *Download Gating Info*

Download a CSV file with the selected channel gates and their respective ranges and a CSV file with the gated selections of segmented cells.

![Screen Shot 2021-04-15 at 10 07 12 PM copy](https://user-images.githubusercontent.com/51902642/114963935-c75dbb80-9e3b-11eb-9859-df25d7b5275e.png)

