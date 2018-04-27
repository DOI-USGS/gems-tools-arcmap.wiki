<a name="top"></a>

Geologic map units do not have arbitrary relations to each other!  Unit B is younger than unit A, or B is the same age as A but a different facies, or B is a subspecies of A, or ...

These relations are commonly shown graphically in a **Correlation of Map Units** diagram (**CMU**) ([example](http://www.dnr.sc.gov/geology/GeologicMap/3_corr.htm)) in which colored, perhaps patterned, and labeled rectangular patches that represent map units are organized by time (vertical axis, higher is younger) and by other dimension(s) such as facies or geography (horizontal axis).  Frequently units are grouped into clusters in age-other space. We read the CMU from top to bottom, left to right, cluster to cluster and within each cluster.  

Geologic maps published by the USGS in recent decades have free-text descriptions of map units organized into a strongly formatted **Description of Map Units** (**DMU**).  The organization of the DMU, created by headings, font variations, and indentation style, is hierarchical--that of a branching tree, extending from root to branch-let tips--and should correspond to that expressed graphically in the CMU.

In some older maps the CMU and DMU are combined, with blocks of text (descriptions of individual map units or groups of map units) arranged in time-other space ([example](https://ngmdb.usgs.gov/Prodesc/proddesc_26346.htm)). 

The organization of the CMU and DMU conveys an essential part of the story of the map. Without the CMU and DMU--perhaps the map has an alphabetical, single-rank list of map units with descriptions--the map says much less.  

GeMS requires that the CMU and DMU be captured in the database report.  

### CMU

The CMU is fundamentally a graphic. It may be created in Illustrator or Paint and stored as a PDF, PNG, or other variety of image file. GeMS allows this. GeMS also provides for representation of the CMU as a feature dataset within the map database. This facilitates consistent symbolization (same unit colors in CMU and map).  

Grab a bar napkin and sketch out the CMU you think fits your map. 

Then, to create the CMU in the GeMS database:

1. Check the **CorrelationOfMapUnits** box when you [create a new database](https://github.com/usgs/GeMS_Tools/wiki/GeMS_ToolsDocumentation#create-new-database).  If you want to add a CMU to an existing database, create a new scratch database (CorrelationOfMapUnits box checked) with the same spatial reference framework as the existing database and copy/paste the scratch CMU into the existing database.
2. Choose the scale at which you will draw the CMU. (Same as the map scale is convenient.) Write this down someplace, perhaps as a one-line note in 00logfile.txt within the database. Get your agency's specification for CMU box size  (USGS: 0.45" x 0.25") and convert this to map units at your chosen scale
3. Open up your editing .mxd (ThisProject-edit.mxd). In the **Table of Contents** pane, right-click on MapUnitPolys and select **Save as Layer File...**  *(Note that we assume you have neither filled out the DMU table nor run Set Symbol Values and your unit polygons are symbolized by MapUnit)*
4. Start a new map document (**File** / **New...**) 
   1. Tap the **Add Data** button, navigate to the layer file you just saved, and add it to your map composition
   2. Rename this layer, from MapUnitPolys (probably) to CMUMapUnitPolys (probably)
   3. Right-click on the layer name, select **Properties...**, go to the **Source** tab, and **Set Data Source...** to ThisProject.gdb/CorrelationOfMapUnits/CMUMapUnitPolys
   4. **SAVE** your map document as ThisProject-CMU.mxd
5. Right-click on CMUMapUnitPolys, Edit Features > Start Editing. Create a rectangle the right size.  Select it, right-click and select Attributes, and assign a value to MapUnit
6. Select, right-click on the newly-colored rectangle and Copy. Right-click somewhere on the screen and Paste. Drag the new rectangle to an appropriate position, then select, right-click on it, **Attributes** and assign a (different) value to MapUnit. Repeat until you have all the necessary rectangles. **Editor▼ Save Edits**
7. Add CMULines to your map composition. Draw any necessary brackets and horizontal rules.
8. Create a new annotation feature class within the CorrelationOfMapUnits feature dataset, add it to your map composition, and add any needed headers to the CMU. **Editor▼ Save Edits**. **SAVE**
9. Add another CMUMapUnitPolys layer to your map composition, drawn above the existing CMUMUP layer. Rename it to CMUMUP--borders and labels. Set the symbolization to No color, surrounded by a 0.4-pt wide black line. Turn labels on and label with MapUnit.  Once you have Set Symbol Values, change Label Field: to Label, and set the font to FGDCGeoAgeSubNum. **SAVE**



### DMU

Once you have the CMU sketched out--or maybe before--you can outline the DMU.  **Please read Appendix C, p. 61-68** in the [draft GeMS specification](https://ngmdb.usgs.gov/Info/standards/GeMS/docs/GeMSv2_draft7g_ProvisionalRelease.pdf), for advice and examples on how a DMU table is put together, particularly the construction of HierarchyKey values. 

There are several ways to make a DMU table. None of them are perfect. 

1. Edit the database DMU table directly. Enter values in fields as they are apparent and revise as needed.  

   1. This works well for a small DMU, but even then you may stumble at editing a several hundred word unit description in a little box in the ArcMap table interface
2. Build the DMU in Excel. **Load** the values into the database DMU table
   1. Works well except for long (>256 character) fields, which the Excel-to-Arc connection will not handle
3. Build the DMU in an Excel, or Word, table. Copy and paste contents of table cells--especially Descriptions--into the database DMU table 
4. Enter MapUnit (and other) values in the database table. Build the DMU, especially the Description field. in Excel, dump to a CSV file, and write a small script that reads the CSV file, builds MapUnitDescriptionDict, and runs an update cursor on the database DMU table, writing MapUnitDescriptionDict values to the appropriate lines
   1. Works pretty well, except that it requires a bit of coding and it can be challenging to handle special characters
5. Build the DMU in Word, using the [USGS map document template](https://github.com/usgs/GeMS_Tools/blob/master/Docs/MapManuscript_v1-0_04-11.dotx) (in the GeMS_Tools/Docs directory), and feed it to script [.docx to DMU](https://github.com/usgs/GeMS_Tools/wiki/GeMS_ToolsDocumentation#.docxtoDMU). 
   1. Would be excellent if it consistently worked. Apparently the format-parsing code in .docx to DMU is not as robust as it could be
   2. Requires installing the lxml package, which some find difficult or impossible (for lack of admin privilege)
   3. Requires that you correctly use MSWord character and paragraph styles


For most users and most maps it will be easiest to 

1. Start the DMU directly in the table interface in ArcMap (#1 above)
2. Flesh the DMU out in an Excel or Word table, then copy/paste values from the Excel/Word table into the Description and FullName fields in the database DMU table (#3 above)
3. Read the HTML transcription of the DMU table generated by the Validate Database script to ensure that the database DMU table says what you wish it to.

##### A DMU example, with explanation

Suppose a simple [geomorphic map](https://github.com/usgs/GeMS_Tools/wiki/MakeNewGeomorphicMap#0.-geologic-map-or-geomorphic-map) has units "alluvial flat", "landslide", "glaciated upland", and "open water". *Note that by convention we don't show open water as a unit in the graphic CMU or text DMU, but open water is necessarily a unit in the GIS representation of many maps, as it covers area and interlocks with other map units.* We might choose to organize these units under two headings. "Holocene Surfaces" (younger, includes alluvial flat and landslide) and "Pleistocene surfaces" (older, includes glaciated upland). 

```
Holocene Surfaces   
	Alluvial flat—Description of alluvial flat map unit… 
	Landslide—Description of landslide map unit… 
Pleistocene Surfaces   
	Glaciated upland—Description of glaciated upland mapunit… 
Open water 
```

The corresponding DMU table will have 6 rows: 

| MapUnit      | Label        | Name                 | Description                                | HierarchyKey | Symbol       |
| ------------ | ------------ | -------------------- | ------------------------------------------ | ------------ | ------------ |
| &lt;null&gt; | &lt;null&gt; | Holocene Surfaces    | &lt;null&gt;                               | 1            | &lt;null&gt; |
| al           | al           | Alluvial flat        | Description of alluvial flat  map unit…    | 1-1          | 172          |
| ls           | ls           | Landslide            | Description of landslide map  unit…        | 1-2          | 291          |
| &lt;null&gt; | &lt;null&gt; | Pleistocene Surfaces | &lt;null&gt;                               | 2            | &lt;null&gt; |
| gu           | gu           | Glaciated upland     | Description of glaciated  upland map unit… | 2-1          | 606          |
| wtr          | &lt;null&gt; | Open water           | Description of open water unit...          | 3            | 411          |

Note the absence of **MapUnit**, **Label**, and **Symbol** values for the headings (Holocene Surfaces, Pleistocene Surfaces). 

**Label** is almost the same as MapUnit—but it is convenient to have a plain-ASCII identifier for map units, whereas some of our map units (probably none on this map) we choose to label with special non-ASCII characters in a [custom font](https://pubs.usgs.gov/tm/2006/11A02/FGDCgeostdTM11A2web_Sec32.pdf) ([download the font here](https://pubs.usgs.gov/tm/2006/11A02/fonts/FGDCGeoAge_win_unix.zip)), such as ^ to indicate the run-together TR that we use for Triassic. Label is a place to store these ASCII string that creates these non-ASCII values, if they are present. Headings, which are not labelled on the map as there do not have corresponding polys, and open water, which by tradition we do not label, have Label = &lt;null&gt;. 

**Name** is the term given in boldface in a traditional map explanation, the fully-written out name of this map unit. 

**Description** is a free-text field. Put whatever you need to here, but it should describe the map unit! Headings have no descriptions but they can have headnotes, which are stored in the Description field. 

**HierarchyKey** is a specially-formatted string (see the GeMS documentation for rules) that expresses the order and arrangement of the DMU. It tells us that alluvial flat (HKey = 1-1) and landslide (HKey = 1-2) are siblings. Landslide (HKey = 1-2) is a variety of Holocene Surfaces (HKey = 1). That Holocene Surfaces (HKey = 1) come before (because they are younger than) Pleistocene Surfaces (HKey = 2).

Typically the **Symbol** field contains tokens for fill symbols in an ArcGIS .style file. The values given here are for colors defined in [USGS Symbols2.style](https://github.com/usgs/GeMS_Tools/blob/master/Resources/USGS_Symbols2.zip). Note that Symbol has values (does not = &lt;null&gt;) only for rows that have corresponding polygons in MapUnitPolys. Heading rows do not have symbol values. 

 

   