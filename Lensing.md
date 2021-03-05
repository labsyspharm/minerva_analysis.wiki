## Lensing

Lensing is an extension for 'cycif_viewer' to allow [focus+context](https://infovis-wiki.net/wiki/Focus-plus-Context) based exploration of image channels and linked single cell data.

This branch integrates our standalone WIP branch for 'cycif_viewer' that implements lens tooling as an OpenSeaDragon pluging.

+ Lensing github: https://github.com/jessupjs/lensing
+ Lensing npm: https://www.npmjs.com/package/lensing
+ Lensing standalone demo: https://the.andwonders.works/vcg/lensing-demo/

<img width="200" alt="Screen Shot 2020-11-10 at 1 20 49 PM" src="https://user-images.githubusercontent.com/36556988/98715362-07ce8000-2358-11eb-97d0-840f8f4a9922.png">

### Installation
Download latest [release](https://github.com/labsyspharm/cycif_viewer/releases) and execute it. This will start a local server on your machine.
Open the browser and navigate to: http://mts-lsp-l06208:8000/

### Setup (for Developers)
1. Clone locally from Github: `git clone -b lensing git@github.com:labsyspharm/cycif_viewer.git`
    + or, switch to branch: `git switch lensing`
2. Run from `readme.md` (no new env updates)

### Functionality

#### *Magnifiers*
Standard | Fisheye | Plateau <br>
<img width="200" alt="Screen Shot 2020-11-10 at 1 03 36 PM" src="https://user-images.githubusercontent.com/36556988/98715952-d4402580-2358-11eb-9870-973ed984cea3.png">
<img width="200" alt="Screen Shot 2020-11-10 at 1 03 59 PM" src="https://user-images.githubusercontent.com/36556988/98715519-46fcd100-2358-11eb-84d1-055850a7e636.png">
<img width="200" alt="Screen Shot 2020-11-10 at 1 08 07 PM" src="https://user-images.githubusercontent.com/36556988/98715629-6bf14400-2358-11eb-9f9c-33f22092a625.png">

#### *Filters*
Generic: Grayscale | Invert | Threshold | Gamma <br>
<img width="200" alt="Screen Shot 2020-11-10 at 1 14 30 PM" src="https://user-images.githubusercontent.com/36556988/98716334-66482e00-2359-11eb-8afe-3f50739ce183.png">
<img width="200" alt="Screen Shot 2020-11-10 at 1 13 50 PM" src="https://user-images.githubusercontent.com/36556988/98716302-57fa1200-2359-11eb-9f1f-e7ffdb2825f9.png">
<img width="200" alt="Screen Shot 2020-11-10 at 1 13 11 PM" src="https://user-images.githubusercontent.com/36556988/98716227-3567f900-2359-11eb-9166-7a0fc5612b53.png">
<img width="200" alt="Screen Shot 2020-11-10 at 1 12 30 PM" src="https://user-images.githubusercontent.com/36556988/98716071-f639a800-2358-11eb-80b3-c3ec54463f13.png">
<br>
Context-adaptive: Sobel Edge <br>
<img width="200" alt="Screen Shot 2020-11-10 at 1 18 54 PM" src="https://user-images.githubusercontent.com/36556988/98716445-92fc4580-2359-11eb-9725-a994a8fb381c.png">
<br>
Data-driven: Segmentation Mask | Channel View | Multi Cell Intensities | Single Cell Intensities <br>
<img width="200" alt="Screen Shot 2020-11-10 at 12 45 01 PM" src="https://user-images.githubusercontent.com/36556988/98711398-ecad4180-2352-11eb-97a2-0eb529b14946.png">
<img width="200" alt="Screen Shot 2020-11-10 at 12 50 02 PM" src="https://user-images.githubusercontent.com/36556988/98711791-70672e00-2353-11eb-821c-5497dba893d3.png">
<img width="200" alt="Screen Shot 2020-11-10 at 12 53 52 PM" src="https://user-images.githubusercontent.com/36556988/98712233-0bf89e80-2354-11eb-853d-3ebefa04172e.png">
<img width="200" alt="Screen Shot 2020-11-10 at 12 57 32 PM" src="https://user-images.githubusercontent.com/36556988/98712600-7f021500-2354-11eb-8df1-06f46167be3a.png">

#### *Keys*

Lens Size
Reduce: [

Increase: ]

Default: \

Lens Filter
*Up first: smart lens

Previous: ⇧ [ , {

Next: ⇧ ] , }

None: ⇧ \ , |

Lens Placement
Toggle put-down/pick-up: p

Lens Photo (WIP)
Quick click: ⇧ p , P

Lens Visibility
Toggle visible/hidden: l

Lens Shape
Toggle visible/hidden: ⇧ l , L

Lens Magnification
Toggle modes: m

Zoom Out: ,

Zoom In: .

No zoom: /

Ruler: ;

