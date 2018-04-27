# Make and color polygons 

### Make polygons

##### Digitize arcs/build polys as you go

Perhaps the most useful.  

Use **Advanced Editing** toolbar

May be helpful to break long arcs that bound many polys--especially loop arcs, like the map boundary--into two or more pieces to avoid building of extra polys

##### Digitize surrounding arcs, bulk build polys

The workstation way.  Automated by Make Polys. 

May use label points, or not. If not, must attribute polys after building.

Problems with leaks.

May choose to rebuild polys after digitization is complete to ensure that poly boundaries coincide with CAF arcs. 

##### Digitize polys directly

No experience.  Need a topology / shared editing to ensure no overlaps and coincidence with CAF arcs

### Assign MapUnit values

### Color polygons

##### Color by Categories using MapUnit

Type in MapUnit value (also Symbol, IdentityConfidence). May also attach a domain to MapUnit, use drop-down list (no typing mistakes, no new units, slow interface)

  i.     Right-click on MapUnitPolys and select Properties… 

​                                                         ii. In the Layer Properties window, select the Symbology Tab 

​                                                         iii.  At the left Show: pane of the Layer Properties window, select Categories/Unique values. 

​                                                          iv.     Set Value Field to MapUnit 

​                                                            v.     Add All Values 

​                                                          vi.     Adjust colors (double-click on each color box) as appropriate. Best to use fill colors without a border: select border, set width to 0.0 and color to No Color

##### Match Symbol to style

Run Set Symbol Values (must have partial DMU)

Set layer symbolization

##### Merge new polygon with existing non-adjacent polygon and explode

### What is the DataSourceID for a polygon?

If it is copied from another source:   DataSourceID = anotherSource

If it is interpreted from a single layer (field notes, aerial photograph, DEM):  DataSourceID = layerDescription

If it is interpreted/merged from another source and multiple layers (the usual situation): DataSourceID = This Study