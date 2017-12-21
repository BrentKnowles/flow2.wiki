# Recent Changes
- set up defaultbox instead of the way I was handling the old colors / fill of the original boxes

# Drawing Rules
* We center text in the boxes unless there's secondary text
* if primary text > 20 characters then secondary text is aligned to bottom, else center
# Scripting
* image(D:\Brent\Documents\tests\axx\uxxx_06.png,600,-100,300,300,0.9,1); 
* calloutbox(text,10,10,1); draws a smaller box with text in upper left of current box"
* line(13,goodarrow|round|twocolor,right, top, left, top);
* text(hello there,-16760832);  -- second param is color
* text(date,-16760832); will show the date

# Formats
* secondline_color - color of the Line() scripting parameter
* secondline_thick
* secondline_color
* calloutboxcolor (SHOULD redo this to be like other boxes) DO WE have a way to set thickness here?
* orphan (need to add thsi to the box format)
Description Text (body text) has its own font (the nodeNote)
* secondaryFontColor
* secondaryFontName
* secondaryFontSize

## Box Formats
These are special and can be created on the fly.
*{box}actionbox
* actionboxcolor
* actionboxthick
* actionboxgradient - column 1 = 1; column 2 = color as int (gradient will then gradient between actionboxcolor and actionboxgradientcolor
* actionboxfont - override font used
* actionboxfontsize - override font size used
* actionboxfontcolor
* heading1secondaryfont  - for the nodeNote text
* heading1secondaryfontsize 
* heading1secondaryfontcolor
**same as above but "outcomebox"
**same as above but "defaultbox" 
-- NOTE: This replaces the **fillcolor** and **boxlinewidth** fields

## Text Field
&en& - will line feed headings
