# Tutte Barycenter Draw

This is the first force directed method introduced by Tutte (“How to Draw a Graph” [Tutte ‘63]) the Implemented version is that of Newton-Rapson which does not contain the degenerate solution where the nodes collapse.

## Try It:
* Illustrative Video: https://www.youtube.com/watch?v=RVMzCV0uPdM&feature=youtu.be
* Tool to generate graphs: https://drive.google.com/open?id=1Yxj8hBNgPaIKaaS8S4LhtzATzbBvgIzW
 Installer for the application in C++, which starts a server listening to requests for graphs triconnessi, responding with the triconnesso graph (gml)
* Online Tool for Drawing: http://simonececcarelli.altervista.org/TutteBarycenterDraw/index.html

## Project Composition:
* C++: The architecture for the creation of tri-connected and planar graphs is implemented in C++ using the **OGDF** library, to get a graph you must send a request to the listening server (written in C ++)
* JavaScript: The architecture for all visualizations is made using JavaScript using **D3.JS**

## Some Graphs Displayed With This Application

![chadè](http://simonececcarelli.altervista.org/TutteBarycenterDraw/images/tutte.png)

![chadè](http://simonececcarelli.altervista.org/TutteBarycenterDraw/images/icon.png)