Scope2Screen is an extension for 'minerva_analysis' to allow [focus+context](https://infovis-wiki.net/wiki/Focus-plus-Context) based exploration of image channels and linked single cell data.

![image](https://user-images.githubusercontent.com/31503434/114732303-67b6c180-9d10-11eb-99d9-394c1b8a51a4.png)
The extension offers (A) Channel & color selection for multi-channel rendering.  (B) A WebGL-based viewer capable of rendering 100+GB sized high-plexed and high-resolution (≥30k×30k) image data in real-time. (C) Interactive lensing forclose-up analysis - the lens shows a multi-channel immune setting that is different from the global context highlighting basic tissue composition. (D) Dotter panel - stores and organizes snapshots of annotated ROIs to filter, restore, navigate to the image location.

The code is available in our lensing-branch of cycif_viewer:
+ Scope2Screen: https://github.com/labsyspharm/minerva_analysis/tree/scope2screen

This branch integrates our standalone WIP branch for 'minerva_anaysis' that implements and customizes lens tooling as an OpenSeaDragon pluging.

+ Lensing github: https://github.com/jessupjs/lensing
+ Lensing npm: https://www.npmjs.com/package/lensing
+ Lensing standalone demo: https://the.andwonders.works/vcg/lensing-demo/

## Installation

### For End Users
Download latest [release](https://github.com/labsyspharm/minerva_analysis/releases) and execute it. This will start a local server on your machine.
Open the browser and navigate to: http://mts-lsp-l06208:8000/

### For Developers
1. Clone locally from Github: `git clone -b lensing git@github.com:labsyspharm/minerva_analysis.git`
    + or, switch to branch: `git switch lensing`
2. Run from [readme.md](https://github.com/labsyspharm/minerva_analysis) (no new env updates)

## Functionality

### *Magnifiers*

Different settings can be used to magnify the lens area. 

To magnify press "." to zoom out press ",". To switch the magifier press "m".

Standard | Fisheye | Plateau <br>

<img width="600" alt="Screen Shot 2020-11-10 at 1 03 36 PM" src="https://user-images.githubusercontent.com/31503434/114742468-c6cd0400-9d19-11eb-88e8-428322be0feb.png">

The lens shape can be changed by pressing "⇧ l".

<img width="200" alt="Screen Shot 2020-11-10 at 1 03 36 PM" src="https://user-images.githubusercontent.com/31503434/114738685-32ad6d80-9d16-11eb-9e2d-6128d9ab7730.png">

### *Image Filters*

The lens offers different image filters. To switch the feature press: Previous lens: "⇧ [" // Next lens: "⇧ ]"

Generic: Grayscale | Invert | Threshold | Gamma | Context-adaptive: Sobel Edge<br>
<img width="175" alt="Screen Shot 2020-11-10 at 1 14 30 PM" src="https://user-images.githubusercontent.com/36556988/98716334-66482e00-2359-11eb-8afe-3f50739ce183.png">
<img width="170" alt="Screen Shot 2020-11-10 at 1 13 50 PM" src="https://user-images.githubusercontent.com/36556988/98716302-57fa1200-2359-11eb-9f1f-e7ffdb2825f9.png">
<img width="175" alt="Screen Shot 2020-11-10 at 1 13 11 PM" src="https://user-images.githubusercontent.com/36556988/98716227-3567f900-2359-11eb-9166-7a0fc5612b53.png">
<img width="175" alt="Screen Shot 2020-11-10 at 1 12 30 PM" src="https://user-images.githubusercontent.com/36556988/98716071-f639a800-2358-11eb-80b3-c3ec54463f13.png">
<img width="175" alt="Screen Shot 2020-11-10 at 1 18 54 PM" src="https://user-images.githubusercontent.com/36556988/98716445-92fc4580-2359-11eb-9725-a994a8fb381c.png">
<br>

### *Image Channel Filters*

The lens offers different image channel filters. To switch the feature press: Previous lens: "⇧ [" // Next lens: "⇧ ]"

Generic: Single Channel| Multi-Channel | Splitscreen 

<img width="255" alt="Screen Shot 2020-11-10 at 1 14 30 PM" src="https://user-images.githubusercontent.com/31503434/114740117-8c626780-9d17-11eb-8b45-fb54b85d8cbb.png">

<img width="295" alt="Screen Shot 2020-11-10 at 1 14 30 PM" src="https://user-images.githubusercontent.com/31503434/114740522-ecf1a480-9d17-11eb-957e-1948eff2338d.png">

<img width="330" alt="Screen Shot 2020-11-10 at 1 14 30 PM" src="https://user-images.githubusercontent.com/31503434/114740902-478b0080-9d18-11eb-9882-3d40e7e6383d.png">



### *Single-Cell Features*

The lens offers different single-cell features, linking extracted single-cell statistics with the image space. To switch the feature press: Previous lens: "⇧ [" // Next lens: "⇧ ]"

Data-driven: Segmentation Mask | Cell Types | Single Cell istribution - Histograms | Single Cell Means - Radial <br>
<img height="200" alt="Screen Shot 2020-11-10 at 12 45 01 PM" src="https://user-images.githubusercontent.com/36556988/98711398-ecad4180-2352-11eb-97a2-0eb529b14946.png">
<img height="200" alt="Screen Shot 2020-11-10 at 12 45 01 PM" src="https://user-images.githubusercontent.com/31503434/114741369-b2d4d280-9d18-11eb-8179-4363f071e3fe.png">
<img height="200" alt="Screen Shot 2020-11-10 at 12 53 52 PM" src="https://user-images.githubusercontent.com/31503434/114742166-73f34c80-9d19-11eb-8b5d-070f96e89942.png">
<img height="200" alt="Screen Shot 2020-11-10 at 12 57 32 PM" src="https://user-images.githubusercontent.com/31503434/114741684-03e4c680-9d19-11eb-9f60-642c0f121d38.png">

### *Snapshots and Annotations*

For a region of innterest (ROI) a snapshots can be taken by pressing "⇧ d". The taken snapshot then appears in the Dotter panel on the right side of the tool.

![image](https://user-images.githubusercontent.com/31503434/114743000-3fcc5b80-9d1a-11eb-8c09-035bc501ba3f.png)

The rich snapshot and annotation process.  (A) During close-up analysis, the user focuses on an ROI and takes a snapshot.  (B) The snapshot is annotated with title and description and saved to a database. (C) The Dotter panel links snapshots to the image space (left). Lens-settings such as channel combination and colors are preserved. (D) Annotated regions can be reactivated as lenses to explore further or fine-tune.

### *Keys*

The lensing features are currently steered via keys (we are working on a user interface/button). Here is a [Cheat Sheet (click for pdf)](https://github.com/labsyspharm/cycif_viewer/files/6312246/Lensing.Keys.pdf) for all possible features:

Reduce: [

Increase: ]

Zoom In: .

Zoom Out: ,

No zoom: /

Ruler: ;

Default: \

Previous lens: ⇧ [ , {

Next lens: ⇧ ] , }

None: ⇧ \ , |

Put-down/pick-up: p

Snapshot: ⇧ d, D

Lens Shape: ⇧ l, L

Toggle visible/hidden: l

Toggle magnification modes: m

Histosearch lens: increase sensitivity with k/reduce with j, trigger search with h, delete current selection with x.

