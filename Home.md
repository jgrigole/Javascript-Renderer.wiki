Javascript-Renderer wiki!

***

A 3D image is referred to as the scene. The scene is consisted of 3-dimensional points called Vertexes and the Vertexes are connected as LineSegments. Models are simply collections of LineSegments and Vertexes.
The scene is sent to the Pipeline to get rendered. The project is currently interfacing with the HTML canvas element to draw images to the web page. The pipeline iterates on the scene objects to draw each LineSegment into the canvas.

Features Supported
* Movement of models in x,y,z dimensions
* Keyboard Interaction
* Color
* Rotation in x,y,z dimensions
