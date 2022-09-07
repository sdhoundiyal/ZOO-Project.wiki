Tasks done:-


1. Explored potential ways to incorporate qgis_core.cpp and other dependencies in order to execute the C++ implementations of the QGIS processing tools. However, given that these files are created during setup they could not be located.
 

2. An alternative method was to use PyQGIS. However, this only includes the basic processing algorithms.
 

3. It was decided to instead set up an interface between Python and the desktop verison of QGIS [1].


The task for next week:-
 
1. Run georeference an image using the python-QGIS desktop bridge.


Currently, I am not blocked on anything.


[1] https://github.com/sdhoundiyal/GSoC_ZOO-Project/blob/main/zoo-project/zoo-services/qgis/setting_up_python/setting_up.py