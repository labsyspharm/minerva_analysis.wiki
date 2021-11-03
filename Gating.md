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

There are buttons next to 'Channels' for saving and loading previous settings via a CSV file or a database created by the tool.

![image2](https://user-images.githubusercontent.com/51902642/140003522-e370c0f4-8c04-4ff7-bd92-ebeebc2c1943.png)

### *Channel Gating*

Select channels for gating under 'CSV Gating' and use the slider to filter segmented cells by intensity range. Click on 'auto' for auto-gating using a Gaussian Mixture Model with 2 components (displayed above the slider with the cell-level distribution).

There are buttons next to 'CSV Gating' for saving and loading previous settings via a CSV file or a database created by the tool.

![image3](https://user-images.githubusercontent.com/51902642/140003994-8d5b270f-b718-4394-8a34-630959798ac9.png)

**Viewing channels for Keratin (red), aSMA (blue), and CD45 (green). Gating for cells with high intensity in the CD45 channel.**

### *Multiple Channels*

Up to 3 channels can be used for gating segmented cells. Click 'Centroids (OR-mode)' to visualize the cells that are selected for each channel gate.

![image4](https://user-images.githubusercontent.com/51902642/140004578-936be0e8-c819-40ec-b8c1-f306e99a4307.png)

**Viewing and gating channels for Keratin (red), aSMA (blue), and CD45 (green). Centroids indicate selected cells for each channel.**

### *Download Gating Info*

Download a CSV file with the selected channel gates and their respective ranges and a CSV file with the gated selections of segmented cells.

![image5](https://user-images.githubusercontent.com/51902642/140004921-d4a03d2a-d565-4c75-bd14-09fff26184fb.png)

