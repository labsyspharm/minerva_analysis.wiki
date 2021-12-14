Welcome to the Minerva Analysis wiki.

This is an `openseadragon` based Cellular Image Viewing and Analysis Tool. It is built with a python `Flask` backend and a `Node.js` javascript frontend

## Core

The basic version of the tool provides a set of core functionalities for large scale exploration of (segmented) images and linked data. These features include data importing and matching, channel-based and cell-based rendering, and linkage between image and extracted features (csv file). A main advantage of the tool is its scalability. On the fly delivery of image channels and segmentation masks sections in the viewport in combination with backend-based data filtering and front-end webgl rendering allow to explore very large and high resultion datasets interactively in the browser.

## Extensions

The codebase (see master branch) can be extended for more specific tasks. (see [Extensions](https://github.com/labsyspharm/cycif_viewer/wiki/Extensions)).

Current Extensions: Lensing (ROI Exploration and Annotation) | Cluster Exploration | Gating | Spatial Neighborhood Analysis

![image](https://user-images.githubusercontent.com/31503434/146080160-99048e21-666d-4e48-8135-9c6d5fd41b50.png)