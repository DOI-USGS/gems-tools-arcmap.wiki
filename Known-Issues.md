A list of issues or bugs that will cause the tools to fail. 
* Translate To Shapefiles - if StandardLithology is present but empty, the ```makeStdLithDict``` function will attempt to iterate over an empty SearchCursor and return a StopIteration error. See Issue 75.
* ```editSessionActive``` function in ```utilityFunctions``` will fail if ```GeoMaterialDict``` is not present. Could replace the existing function with one that checks for .ed.lock files in the gdb folder. See Issue 73.
