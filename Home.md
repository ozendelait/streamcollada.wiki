Web-Frontend to visualize streaming COLLADA 3D content. This work is sponsored by AIT - Austrian Institute of Technology and HCI , the Heidelberg Collaboratory for Image Processing (IWR, University of Heidelberg)

### TODO Sascha:

* Write Wiki summary on streaming of COLLADA Files using HTTP Multiparts
* Investigate & Write summary on State of the Art of streaming geometry data (example: VRML) and common features therein

### TODO Kevin:

* Improve Visualization Frontent code to support variable user viewpoint within changing mesh streaming
* Check support of zipped dae by using models with textures
* Support obj files in addition to dae (only if little effort)

Next Meeting: 2017-12-04 12h15 Berl.Str

### Stream 3D geometry examples/RFC's:

* A Framework for Streaming Geometry in VRML:
 https://pdfs.semanticscholar.org/edab/7314e888cb1a574d42d03bbb1742163ceeab.pdf

### Web-Frontends for visualizing 3D content:

* http://tech.vg.no/demos/webgl-model-viewer/

### The Collada file format

### HTTP Multipart streaming
The HTTP Multipart protocol is commonly used to upload files to a server or vice versa.
### Project concept
We use a NodeJS server to handle the requests simultaneously stored in a queue. As soon as he gets a request, he starts streaming the locally stored collada files. The client sends a post request to the server, the server answers with multipart/form-data.
The client is also a NodeJS server.
![](https://pasteboard.co/GW5dbsJ.png)
### State of the art of streaming geometry data
VRML:
VRML features: Animation, sound, lighting; can interact with the user
X3D:Succesor of VRML