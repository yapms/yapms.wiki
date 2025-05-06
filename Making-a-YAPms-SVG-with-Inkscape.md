# This page is under construction.

# Part 1: Tools
For this guide, the only tool you'll need is [Inkscape](https://inkscape.org/), a program for editing SVG files.

# Part 2: Obtaining an SVG
There are two ways to get an SVG to be edited in Inkscape. The first is by importing a GeoJSON or Shapefile into YAPms at https://yapms.com/app/imported, which will automate much of the work for you. The second method is by downloading an SVG from online (Wikipedia usually has good ones) and setting all attributes yourself. You could also trace an image, which is covered in [this Inkscape guide](https://inkscape-manuals.readthedocs.io/en/latest/tracing-an-image.html).

## From GeoJSON/Shapefiles (preferred)
Most developed nations and subdivisions have geographic portals with files containing boundaries for geographic divisions. My home state of Michigan's portal is [here](https://gis-michigan.opendata.arcgis.com/), for example. If I search for state house districts on this site and navigate to a dataset and press the download button, I will be greeted with a set of options like this:

<img src="https://github.com/user-attachments/assets/4efbbfc5-c9eb-4cba-954a-b16213de6c13" width="300px"/>

The options that are interest in our case is the "Shapefile" and "GeoJSON" options. Either of these options work for YAPms, but GeoJSON is usually a little easier to work with as it is only one file. Once I have downloaded one of these files, I can navigate to https://yapms.com/app/imported (or open the "Custom Map" dialog).

# Part 3: Adding basic attributes
A YAPms map relies upon some basic structure to be usable within the app. There are three rules you must follow:
- The SVG must consist of a group element `<g>` with the `map-type` attribute set to "regions". 
-
-

For example, here is a simple map that follows these three rules:
```

```

If you have used a GeoJSON or Shapefile in creating your map, this basic structure has been taken care of, along with the `value` attribute (which will be discussed in a second)

Additionally,

# Part 4: Other attributes

# Part 5: Map metadata
You may have noticed, up to this point, we have not changed any information about the candidates, title, or source of the map. Our map may also have no borders if we made it ourselves. Configuring these attributes of our map will be the topic of this section.

## 

