# Integrating ZOO-services with QGIS

## Abstract

The ZOO-Project is an open-source implementation of the OGC's (Open Geospatial Consortium) Web Processing Service (WPS) standard. It provides ready-to-use services implemented in C and Python. These services are based on open source libraries and are compliant with OGC standards, with minor modifications in their source code. Before GSoC, the available services were those based on Geospatial Data Abstraction Library (GDAL), Computational Geometry Algorithms Library (CGAL), the Orfeo Toolbox and GRASS GIS.  This GSoC focused on expanding the services available in the ZOO-project by incorporating tools from QGIS as first-citizen services of the ZOO-project. This goal was achieved by developing a bridge connecting the QGIS processing toolbox to the ZOO-project. Three processing tools: affine transforms, estimating centroids of geometries, and topological colouring were incorporated as services. Comprehensive descriptions and python implementations of other tools were also created, which can be incorporated as ZOO-services. Finally, the bridge implemented during this GSoC can be used to incorporate any of the over 300 tools of the QGIS processing toolbox as native services of the ZOO-Project.

## State of the art Before GSoC: 

The ZOO-Project provides ready-to-use services implemented in C and Python. These services are based on open source libraries and are compliant with OGC standards, with minor modifications in their source code.
These services are:
