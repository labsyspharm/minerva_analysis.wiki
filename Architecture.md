Cycif_Viewer is an openseadragon based Cellular Image Viewing and Analysis Tool. It is built with a python Flask backend and a Node.js javascript frontend.

# Components

<img src="https://user-images.githubusercontent.com/31503434/89572284-ead55e80-d7f6-11ea-925d-82837ab61135.png" align="middle" style="border: 1px solid black" width="800px" /> 

# Image Handling

<img src="https://user-images.githubusercontent.com/31503434/89570023-92e92880-d7f3-11ea-92f3-06d6675ed8fa.png" align="middle" style="border: 1px solid black" width="400px" /> 

<img src="https://user-images.githubusercontent.com/31503434/89571017-faec3e80-d7f4-11ea-8ebc-e2aa77aeb791.png" align="middle" style="border: 1px solid black" width="800px" /> 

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