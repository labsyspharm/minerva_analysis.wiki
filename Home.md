Welcome to the CyCIF Viewer wiki.

This is an `openseadragon` based Cellular Image Viewing and Analysis Tool. It is built with a python `Flask` backend and a `Node.js` javascript frontend

## Core

The basic version of the tool provides a set of core functionalities for large scale exploration of (segmented) images and linked data. These features include data importing and matching, channel-based and cell-based rendering, and linkage between image and extracted features (csv file). A main advantage of the tool is its scalability. The deepzoom format for handling image channels and segmentation masks in combination with backend-based data filtering allow to explore very large and high resultion datasets interactively in the browser.

## Extensions

The codebase (see master branch) can be extended for more specific tasks. (see Extensions).