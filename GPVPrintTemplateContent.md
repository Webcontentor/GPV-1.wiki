The GPVPrintTemplateContent table defines the graphical elements that can be placed on printable maps.  All coordinates are based on a lower-left page origin.  Please note that three different units of measure are used here: inches, points and pixels.  Be sure to specify values in the correct units for each column.

### Columns
* **TemplateID** - The ID of the printable map template (not null). Links to [GPVPrintTemplate](GPVPrintTemplate).
* **SequenceNo** - A number specifying the drawing order of this printable map element (not null).  Elements can draw on top of one another.
* **ContentType** - One of the following which defines the type of element to draw (not null):
  * _box_ - Draws a box with an outline or fill.  All other types that follow are simply variations of _box_. During printable map configuration, you can set all elements to this type for initial layout, then change them to their specific types later.
  * _date_ - Draws today's date as text.
  * _image_ - Draws the image specified in the **FileName** column.
  * _input_ - Draws the text that the user specifies in a text box on the Create Printable Map interface.  Use **DisplayName** below to label the text box.  Note that this replaces the _title_ type from previous versions.
  * _legend_ - Draws the legend for the current map.
  * _map_ - Draws the current map.
  * _overviewmap_ - Draws the current overview map from the Location tab.
  * _scale_ - Draws the current map scale as an engineering scale (e.g. 1" = 1000 ft).
  * _scalefeet_ - Draws the current map scale as the number of feet per inch (e.g. 1000 ft).
  * _text_ - Draws the text specified in the **Text** column or from the file specified in the **FileName** column.
* **DisplayName** - The label to show next to the text box on the Create Printable Map interface when **ContentType** is _input_. 
* **OriginX** - The X-coordinate of the origin of this element in inches (not null).
* **OriginY** - The Y-coordinate of the origin of this element in inches (not null).
* **Width** - The width of this element in inches (not null).  Note that text may not completely fill this width.
* **Height** - The height of this element in inches (not null).  Note that text may not completely fill this height.
* **FillColor** - The [color](http://en.wikipedia.org/wiki/Web_color) for filling the interior of this element's box.  If null, the box is not filled.
* **OutlineColor** - The [color](http://en.wikipedia.org/wiki/Web_color) of the outline of this element's box.  If this or **OutlineWidth** is null, the outline is not drawn.
* **OutlineWidth** - The width of the outline of this element's box in pixels.  If this or **OutlineColor** is null, the outline is not drawn.
* **LegendColumnWidth** - The width of a column in the legend in inches when **ContentType** is _legend_.  Text in the legend will be truncated to this width.  If null, defaults to a calculated width based on the **FontSize**.
* **Text** - The text to draw when **ContentType** is _text_.
* **TextAlign** - The horizontal alignment of the text relative to the box when **ContentType** is _date_, _scale_, _text_ or _title_.  Valid values are _left_, _center_ and _right_.  If null, defaults to _center_.
* **TextWrap** - Specifies whether to wrap text in the box, 1 for yes and 0 for no, when **ContentType** is _date_, _scale_, _text_ or _title_.  If null, defaults to 0 (no).  When wrapping is off, the text draws at the bottom of the box and will extend outside of the box if it is too long.  When wrapping is on, the text starts drawing at the top of the box, wraps lines of text down the box, and cuts off excess text if it's too long.
* **FontFamily** - The name of the font for drawing text when **ContentType** is _date_, _scale_, _text_ or _title_.  Valid values are _Courier_, _Helvetica_ and _Times Roman_.  If null, defaults to _Helvetica_.
* **FontSize** - The size of the text in points when **ContentType** is _date_, _scale_, _text_ or _title_.  If null, defaults to 12 points.
* **FontBold** - Specifies whether to display text in bold, 1 for yes and 0 for no, when **ContentType** is _date_, _scale_, _text_ or _title_.  If null, defaults to 0 (no).
* **FileName** - The name of a file containing content for this element depending on **ContentType** as follows:
 * _image_ - An image file found in the _Images/Print_ directory of the GPV website.
 * _text_ - When **Text** is null, a text file found in the _Text/Print_ directory of the GPV website.
* **Active** - Specifies whether this element should be available for use, 1 for yes and 0 for no.  If null, defaults to 0 (no).

### Sample Code
* [Amherst, MA PrintTemplate and PrintTemplateContent tables in xls format](https://raw.githubusercontent.com/AppGeo/GPV/master/WikiImages/AmherstGpvPrintConfig2009.zip) (August, 2009, GPV 3.1)