---
typora-copy-images-to: WikiImages
---

# Configure ArcMap

How you configure ArcMap is a matter of preference. Here are some of mine. 

I strongly encourage you to set a significant [Sticky-move tolerance](#StickyMoveTolerance) and enable [Snapping](#Snapping).



### Default to relative path names

Tap **Customize** on the ArcMap toolbar and select **ArcMap Options...**

![1524423421129](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages\1524423421129.png)![1524423457124](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages\1524423457124.png)

On the **General** tab of the **ArcMap Options** window, ensure that **Make relative paths the default for new map documents** is checked. 

If you have already created a map document without making relative paths the default, you can set relative paths for the document by tapping **File** on the ArcMap toolbar, selecting **Map Document Properties...**, and in the **Map Document Properties** window checking **Store relative pathnames to data sources** (near bottom of window).



### Toolbars

Tap **Customize** on the ArcMap toolbar again, and select Toolbars. I choose to work with the following always enabled:

- Advanced Editing
- Editor
- Snapping
- Standard
- Tools
- Topology



### Extensions

They are not generally relevant to GeMS, but I like to have **3D Analyst** and **Spatial Analyst** enabled.



### <a name="StickyMoveTolerance"></a>Sticky-move tolerance

On Editor toolbar, click Editor dropdown and select Options

![1524422816670](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages/1524422816670.png)![1524422900285](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages/1524422900285.png)

In the **Editing Options** window, on the **General** tab, set **Sticky move tolerance:** to some moderately large number (20 in the example here).  *If you leave it at zero, it is very easy to inadvertently move features while selecting them!* This can be a disaster if you, for example, move map-unit polygons relative to their bounding contacts. 



### Add GeMS_Tools

Open the **ArcToolbox** window ![1524424514270](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages\1524424514270.png)and right-click on an empty area to ![1524424632833](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages\1524424632833.png) to bring up the Add Toolbox window. 

In the Add Toolbox window, navigate to your GeMS_Tools directory ![1524425086350](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages\1524425086350.png)

and select the appropriate toolbox (.tbx) file: **GeMS_ToolsArc10.5.tbx** if you are using ArcGIS 10.5 or higher, **GeMS_ToolsArc10.tbx** if you are using Arc 10--Arc 10.4. 

I then usually right-click again on an empty area of the **ArcToolbox** window and **Save Settings... To Default**. But this seems to make little difference!  I find I usually have to re-add GeMS_Tools whenever I open a new .mxd.

  

### <a name="Snapping"></a>Snapping

Load an editable feature class, such as ContactsAndFaults. Start Editing. On the Snapping toolbar, hit the dropdown and ensure that **Use Snapping** is checked (red below). You may want to also check **Snap to Sketch** (blue below) so that single-arc loops snap to themselves.

 ![1524425642933](C:\Users\rhaugerud\Code\GeMS_Tools.wiki\WikiImages\1524425642933.png)



### FGDC Symbology

The GeMS schema does not require the use of any particular symbols.  But we encourage you to use the symbols defined in [FGDC Digital Cartographic Standard for Geologic Map Symbolization](https://ngmdb.usgs.gov/fgdc_gds/), FGDC-STD-013-2006.  These are, for the most part, implemented in 

- [style file created by Geological Survey of Canada](https://ngmdb.usgs.gov/Info/standards/GeMS/docs/GSC_FGDC-style.zip) (5.7 MB, requires administrator privileges to install included fonts) 
- [style file created by Alaska Division of Geological and Geophysical Surveys](https://ngmdb.usgs.gov/Info/standards/GeMS/docs/AKDGGS-style_10-2013.zip) (33.4 MB, no font installation required)
- [USGS Symbols2.style](https://github.com/usgs/GeMS_Tools/blob/master/Resources/USGS%20Symbols2.style), included in the Resources directory of the GeMS_Tools, includes the GSC implementation of the FGDC symbols and WPGCMYK shadeset (fill colors).  Requires administrator privileges to install the [FGDCGeoSym fonts](https://github.com/usgs/GeMS_Tools/blob/master/Resources/GSC_FGDC-fonts.zip) which are a separate download