# Proposal
## Brief Description
The ZOO-Project is an open-source implementation of the OGC's (Open Geospatial Consortium) Web Processing
Service (WPS) standard.
WPS Interface Standard provides rules for standardizing how inputs and outputs (requests and responses) for
geospatial processing services (eg. polygon overlay). WPS also standardizes how a client can request the execution of a
process, and how the output from the process is handled.
The ZOO-Project consists of four components:-
1. The ZOO-Kernel:- C implementation of a WPS compliant server, that allows management and chaining of
individual WPS services.
2. ZOO-Services:- A collection of geospatial tools implemented according to the WPS standard. These tools
include methods from open-source libraries such as from open-source libraries: GDAL, GRASS GIS,
OrfeoToolbox, CGAL and SAGA GIS.
3. ZOO-API:- A server-side JavaScript API managing available WPS services
4. ZOO-Client:- A client-side Javascript API for communicating with a WPS server.
While a number of tools are provided as ready-to-use services, their scope is limited, and these services need to be
greatly expanded. This can be done by integrating ZOO-Services with the QGIS processing framework, which is a
processing environment that can be used to call native, and third-party, algorithms from QGIS. By integrating the
QGIS processing framework with Zoo-Services, processes compatible with QGIS can easily be incorporated into the
ZOO-Project as first-citizen services.  The project would thus allow processing tools that are natively part of QGIS to be incorporated as ZOO-Services, as well as provide support for the addition of QGIS plugins in the future.
The project would involve implementing a python based bridge for integrating QGIS processing framework similar to the wps-grass-bridge for GRASS GIS  and the Optional Orfeo Toolbox support for the Orfeo Toolbox.
![Status of ZOO-Project before QGIS](https://drive.google.com/file/d/1Tvu6s3wJDzdqKPGZ4xPZp-rzyYB9LzJL/view?usp=sharing)
![Status of ZOO-Project after QGIS](https://drive.google.com/file/d/1UF3QgtxhaTR6-ZpOheRxnaWTbyP3g0lt/view?usp=sharing)
## State of the project before GSoC:
The ZOO-Project provides ready-to-use services implemented in C and Python. These services are based on open source libraries and are compliant with OGC standards, with minor modifications in their source code.
These services are:
### Based on GDAL
GDAL (Geospatial Data Abstraction Library) is an open-source library for handling basic raster and vector geospatial data formats, translating between them, and performing basic geospatial processing. Documentation for the GDAL implementation of these services and other methods can be found [here](https://gdal.org/programs/index.html).
<html><body>
<!--StartFragment--><p dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-ad7841dd-7fff-ef55-e57e-250832424672"><span style="font-size:12pt;font-family:'EB Garamond',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Table 1: GDAL based ZOO-services&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Service | Description
-- | --
Gdal_Contour | Builds vector contour lines from a raster elevation model
Gdal_Grid | Creates regular raster grid front the scattered data read from an OGR data source
Gdal_Dem | Tools for the analysis of raster elevation models
Gdal_Ndvi | Calculates Normalized Difference Vegetation Index on a raster file.
Gdal_profile | Fetches the elevation profile of a raster DEM in the form of XYZ values along a straight line
Gdal_translate | Converts raster data between different formats
Gdal_Warp | Mosaics, reprojects or warps raster images
Ogr2Ogr | Converts vector data between different formats
Base-vect-ops | Tools for spatial analysis of single and multiple vector geometries

</div><!--EndFragment-->
</body>
</html>


### Based on CGAL

CGAL (Computational Geometry Algorithms Library) is a  C++ implementation of a collection of geometric algorithms, addressing needs in areas such as GIS (Geographic Information Systems), CAD (Computer-Aided Design), molecular biology, medical imaging, computer graphics, and robotics.

<html><body>
<!--StartFragment--><p dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-2ac9d90f-7fff-983a-6a43-976112f1455f"><span style="font-size:12pt;font-family:'EB Garamond',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Table 2: CGAL based ZOO-services&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Service | Description
-- | --
Cgal_Delaunay | Computes edges of Delaunay triangulation given a set of data points. Documentation for the CGAL implementation can be found [here](https://doc.cgal.org/latest/Manual/packages.html#PartTriangulationsAndDelaunayTriangulations).
Cgal_Voronoi | Computes edges of a Voronoi Polygon given a set of data points. Documentation for the CGAL implementation can be found [here](https://doc.cgal.org/latest/Manual/packages.html#PartVoronoiDiagrams).

</div><!--EndFragment-->
</body>
</html>


### Based on GRASS GIS

GRASS(Geographic Resources Analysis Support System) GIS is a  C++ based platform for processing, modelling, visualizing and managing geospatial data. In the past the wps-grass-bridge library of the ZOO-Project allowed GRASS GIS 7 modules to be used as ZOO-Services. However, programmes introduced in subsequent releases of GRASS GIS are not supported as ZOO-Services. Documentation for  GRASS 8 can be found [here](https://grass.osgeo.org/grass80/manuals/index.html).

### Based on Orfeo Toolbox

The OrfeoToolbox is a collection of tools for processing remote sensing data. Use-cases include ortho-rectification, pan-sharpening, classification, SAR processing. Similar to GRASS GIS, Orfeo Toolbox Applications can be used as ZOO-Services without any modification using the Orfeo Toolbox support. Documentation for the Orfeo Toolbox applications can be found [here](https://www.orfeo-toolbox.org/CookBook/Applications.html).

## Benefits to the community/Additions the project will bring to the software

The project will make a wide variety of services natively available through the ZOO-Project. These services would comply with the WPS standard, and also with the OGC API processes.
QGIS and the ZOO-Project are both important standard driven software, which would be brought together by this project. This would allow complex processes to be made available as ready-to-use interoperable services to the community.

## Future Developments
Integration of the ZOO-Kernel into QGIS for accessing the ZOO-Project’s processing capabilities from QGIS.

## Deliverables
1. Python framework for service execution in ZOO-Project.
2. QGIS processing toolbox made available as First Citizen services of the ZOO-Kernel over the web
3. Documentation for the Python framework and the services added to the ZOO-Project
4. Exhaustive UI demo for using the services added during this project and for adding other QGIS processes as ZOO-Services

## Timeline
<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-81f77206-7fff-e80f-2b54-aeffd69075d0">

Time-period | Tasks and targets
-- | --
Community bonding period: May 20th - June 12th | Create a wiki page for the project. Get in touch with the community, introduce my project ideas, and incorporate feedback. Update the proposal and share it with the community. Set up the development environment to study the code-base for the QGIS processing framework by fixing a small bug and writing some simple unit tests. Submit a pull request for the bug fix to the official repository.
Coding Phase 1:June 13th - July 20th | Implement a Python framework for service execution test the framework by implementing a simple ‘Hello world serviceAdd two QGIS processes as ZOO-ServicesDocument the service execution framework, and added services. Create UI demos for the added services
Evaluation for phase 1:July 21st - July 29th | Phase 1 evaluation
Coding Phase 2:July 25th -September 4th | Add six QGIS processes as ZOO-ServicesDocument the added services, and create UI demos for the added services
Evaluation for phase 2:September 5th - September 12th | Phase 2 evaluation
Extended coding phase: September 12th - November 13th | Add the final set of twelve QGIS processes as ZOO-services document the added services and create UI demos for the added services
Final report: November 14th - November 21st | Compile the Final report for the project
Final evaluation: November 2nd - November 28th | Final project evaluation

</div><br /><!--EndFragment-->
</body>
</html>

# Log of pull-requests

To be added

# Slides

To be added

# Final report

To be added

# Weekly reports

To be added

## Community Bonding period (May 20th - June 12th)
- [x] Request writing access to the OSGeo wiki, for editing all info related to my project.

- [ ] Set up the development environment.

- [x] Interact with mentors, introduce myself to the community, and actively get involved in the discussion.

- [x] Set up a wiki page to keep track of weekly progress.

- [x] Add a wiki link to OSGeo's accepted student's wiki page.

- [x] Study GSoC students guide and the OSGeo recommendations for students.

- [x] Introduce myself and my project on OSGeo's SOC mailing list and the ZOO-Project's Slack.

- [ ] Study the code-base for the QGIS processing framework.

- [x] Create a public repository [GSoC-ZOO-Project](https://github.com/sdhoundiyal/GSoC_ZOO-Project) where all my works are reflected in the GSoC period.
