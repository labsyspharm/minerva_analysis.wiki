Cycif_Viewer is an openseadragon based Cellular Image Viewing and Analysis Tool. It is built with a python Flask backend and a Node.js javascript frontend.

# Components

The server delivers the imported image and feature data on demand to the client. A restful interface offers different endpoints to the client ranging from data access to different computational tasks that are implemented in the respective extension.

<img src="https://user-images.githubusercontent.com/31503434/89572284-ead55e80-d7f6-11ea-925d-82837ab61135.png" align="middle" style="border: 1px solid black" width="800px" /> 

## Directory Structure
```
├── README.md
├── app.py
├── requirements.yml
├── server
├── static
│   └── data
│  	├── external
│       └─── frontend
│  		├── src
│ 		├── css
│ 		└── js
│ 		     ├── main.js
│ 		     ├── services
│ 		     ├── vendor.js
│ 		     └── views
│    
└── templates
```
* `server` contains all python backend code
* `frontend` contains all `Node.js` frontend code, which is specifically in `/src/js/views` and `/src/js/services`
* `templates` contains the `Jinja` templates

# Image Handling

The viewer uses pyramid formats such as deepzoom to split the images into multiple tiles. Hence, instead of loading an image as a whole in the browser, the client just needs to query the tiles for the current viewport and zoom level.

<img src="https://user-images.githubusercontent.com/31503434/89570023-92e92880-d7f3-11ea-92f3-06d6675ed8fa.png" align="center" style="border: 1px solid black" width="300px" /> 

To allow flexible on-demand rendering, every image channel is stored as individual image pyramid.

<img src="https://user-images.githubusercontent.com/31503434/89571017-faec3e80-d7f4-11ea-8ebc-e2aa77aeb791.png" align="middle" style="border: 1px solid black" width="800px" /> 

# Rendering

## Channel-based Rendering
Considering the user has activated two channels in the front-end, tiles from these channels (matching the viewport and zoom level) are requested, intensity values are mapped to color,combined, and rendered.

<img src="https://user-images.githubusercontent.com/31503434/89805759-20828c00-db04-11ea-9282-f72f4ab2d2dd.png" align="middle" style="border: 1px solid black" width="800px" /> 

## Cell-based Rendering

The segmentation mask is also stored and delived as tile-pyramid, similar to the image channels. This allows to color all pixels associated with a selected ID. This way, selected cells can be highlighted, or cells can be colored based on classification, clustering, or manual labelling.

<img src="![image](https://user-images.githubusercontent.com/31503434/89807157-2e391100-db06-11ea-9322-8cea9de634a0.png)" align="middle" style="border: 1px solid black" width="800px" />

