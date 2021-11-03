Gating is an extension for 'minerva_analysis' that enables filtering of selected image channels based on the channel's intensity value range. Users can visualize the subset of segmented cells that are selected based on the channel filters and export the list to a csv file.

![Screen Shot 2021-11-02 at 9 24 21 PM](https://user-images.githubusercontent.com/51902642/139992180-d4fc1699-b6f2-4359-8216-65e60e6f0351.png)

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

Select channels for viewing under 'Channels' and use slider to adjust contrast. Click on 'auto' for auto-contrasting using a Gaussian Mixture Model with 3 components (displayed above the slider with the pixel-level distribution).

![image2](https://user-images.githubusercontent.com/51902642/140000458-c9b154b9-a87f-42a2-8423-0539ced15518.png)

### *Channel Gating*

Select channel for gating under 'CSV Gating' and use slider to filter segmented cells by intensity range.

![Screen Shot 2021-04-15 at 10 05 58 PM](https://user-images.githubusercontent.com/51902642/114962930-a5fbd000-9e39-11eb-886d-3e3d2004a2b6.png)

**Viewing channels for DNA1 (blue) and CD7 (red). Gating for cells with high intensity in CD7 channel.**

### *Multiple Channels*

Up to 3 channels can be used for gating segmented cells. Click 'Centroids (OR-mode)' to visualize the cells that are selected for each channel gate.

![Screen Shot 2021-04-15 at 10 06 29 PM](https://user-images.githubusercontent.com/51902642/114963104-fffc9580-9e39-11eb-85ba-dabc027c9071.png)

**Viewing and gating DNA1 (blue) and CD7 (red) channels. Centroids indicate selected cells for each channel.**

### *Download Gating Info*

Download a CSV file with the selected channel gates and their respective ranges and a CSV file with the gated selections of segmented cells.

![Screen Shot 2021-04-15 at 10 07 12 PM copy](https://user-images.githubusercontent.com/51902642/114963935-c75dbb80-9e3b-11eb-9859-df25d7b5275e.png)

