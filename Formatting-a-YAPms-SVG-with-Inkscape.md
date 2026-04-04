# Part 1: Tools & Terminology
## Tools
For this guide, the only tool you'll need is [Inkscape](https://inkscape.org/), a program for editing SVG files. Throughout this guide, having the XML Editor open in Inkscape will be crucial. The XML Editor can be opened using this button in the top bar, or the corresponding shortcut, Ctrl+Shift+X:

![image](https://github.com/user-attachments/assets/78a82463-4aec-4d59-8cc5-a3fd072ad6b3)

## Terminology
YAPms SVG's are specially formatted SVG (scalar vector graphics) files. SVG is an application of XML (eXtensible Markup Language). As such, it is useful to understand some XML terms before proceeding further. You will need to know the following terms for this guide:
- **attribute**: A name and its value which are included inside an XML tag. For example, in the tag `<path isbn="0-395-73679-X">`, `isbn` is the attribute name and the attribute's value is `0-395-73679-X`.
- **element**: A block of text in an XML document made up of a start and end tag, and the content between the tags. For example, `<path id="path4249"></path>` and `<g id="g1">` are both elements.
    - Element is another name for the "nodes" that you can select in Inkscape's XML Editor.
- **child**: An XML element located inside another XML element.
- **parent**: An XML element which contains another XML element. The XML element contained by the parent is the child element.

Definitions were sourced from https://help.hcl-software.com/dom_designer/14.0.0/basic/H_XML_TERMINOLOGY_9844.html before editing.

Additionally, you will want to know what a [string](https://en.wikipedia.org/wiki/String_(computer_science)) (the Computer Science term) is. Wikipedia describes a string as a "sequence of characters". For example, "tree" is a string of 4 characters.

# Part 2: Obtaining an SVG
There are two ways to get an SVG to be edited in Inkscape. The first is by importing a GeoJSON or Shapefile into YAPms at https://yapms.com/app/imported, which will automate much of the work for you. The second method is by downloading an SVG from online (Wikipedia usually has good ones) and setting all attributes yourself. You could also trace an image, which is covered in [this Inkscape guide](https://inkscape-manuals.readthedocs.io/en/latest/tracing-an-image.html).

## From GeoJSON/Shapefiles (preferred)
Most developed nations and subdivisions have geographic portals with files containing boundaries for geographic divisions. My home state of Michigan's portal is [here](https://gis-michigan.opendata.arcgis.com/), for example. If I search for state house districts on this site and navigate to a dataset and press the download button, I will be greeted with a set of options like this:

<img src="https://github.com/user-attachments/assets/4efbbfc5-c9eb-4cba-954a-b16213de6c13" width="300px"/>

The options that are interest in our case is the "Shapefile" and "GeoJSON" options. Either of these options work for YAPms, but GeoJSON is usually a little easier to work with as it is only one file. Once I have downloaded one of these files, I can navigate to https://yapms.com/app/imported (or open the "Custom Map" dialog).

From here, I can upload my GeoJSON or Shapefile using the provided file input, and change the projection.

<img src="https://github.com/user-attachments/assets/9bbf55d5-8a67-4c44-98fb-cf64fcd8af41" width="300px"/>

Once you hit "Load Custom Map", YAPms will convert your GeoJSON or Shapefile boundaries into a YAPms-compatible SVG, with all the basic structure done. To download this SVG for further work, press the "Export Current Map as SVG" button on the bottom of the Custom Map dialog. You can now open this SVG in Inkscape.

## From the Internet (More work!)
For elections that may be more obscure, fictional, or from nations with less developed information services, using an SVG created by someone else can be useful. Such SVGs are often found on Wikipedia articles for elections. Once you have downloaded your desired SVG file, just open it in Inkscape.

# Part 3: Adding basic structure
A YAPms map relies upon some basic structure to be usable within the app. There are three rules you must follow:
- The SVG must consist of a group element `<g>` with the `map-type` attribute set to "regions". 
- This `<g>` must contain `<path>` elements as children, each of which represents one region.
- Each `<path>` element must have a unique value for the `region` property, to distinguish it from other `<path>` elements.

**If you have used a GeoJSON or Shapefile in creating your map, this basic structure has been taken care of, and you can skip to the explanation about the `value` attribute later in this part.**

For example, here is what a simple map that follows these three rules looks like in the XML editor:

![image](https://github.com/user-attachments/assets/0f1b373d-4754-417a-a03c-1e6a59dc93a4)

On the side, you can see the `map-type` attribute is set to "regions" for this group, as it should be.

## The group element
The SVG you've downloaded from the internet should have a bunch of different regions. It might be that these regions are contained in groups already, like on [this map](https://en.wikipedia.org/wiki/2023_Toronto_mayoral_by-election#/media/File:Toronto_mayoral_election,_2023_results_by_ward.svg) of the Toronto mayoral election:

![image](https://github.com/user-attachments/assets/fb832e90-cb5a-422c-a9e5-0ffa19dfe875)

_Example of a bunch of groups in the XML Editor_

You don't want these groups. To get rid of them and be left with just `<path>` objects for your regions, select each group in the XML editor and ungroup them, either by using Object>Ungroup in the topbar, or Ctrl+U.

![image](https://github.com/user-attachments/assets/661dfca5-fbb9-4a34-96cb-33b18eeb6137)

_Example of no groups in the XML Editor_

Now, you want to group all of your region paths together into one big group. To do this, select all of the <path> elements on your map and group them together using Object>Group in the topbar, or Ctrl+G.

![image](https://github.com/user-attachments/assets/dfe34a54-5ebe-4007-9665-05b709d94393)

_Example of all region paths in one big group in the XML Editor_

Now, for YAPms to recognize that this group contains all of your region elements, you must add the `map-type` attribute to this group and set it to "regions". You can do this in the XML Editor by selecting your group element, pressing the + button in the top left corner of the attributes section, typing in "map-type" for Attribute Name, and "regions" for Attribute Value

![image](https://github.com/user-attachments/assets/4dba01aa-48c3-4365-a837-e11eb7d26c34)

_Example of correctly set map-type attribute_

If you import your map into YAPms after this stage, if all is done correctly, you should be able to interact with your regions, but only one region should be updated when you do. We will fix this in the next section.

<img src="https://github.com/user-attachments/assets/f72c59ae-d012-4509-9c08-1eb413318a48" width="40%"/>

_Example of interactions only updating one region_

## Setting the region attribute
As mentioned in the end of the last section, only one region will be updated regardless of which region you click. This is obviously not what you want. To fix this, we need to set the region attribute on each `<path>`/region element to a unique value for that region. This can be done in the XML Editor by selecting your path element, pressing the + button in the top left corner of the attributes section, typing in "region" for Attribute Name and typing in a unique value for Attribute Value. **The region attribute can take on any text value, but that value must be unique and must be used only for that region.** Most YAPms maps use numbers for the region attribute, but you can also use more descriptive information, like a state abbreviation.

![image](https://github.com/user-attachments/assets/61e92983-d408-464a-b9a8-3f643565dd9f)

_Example of setting the region attribute to "1" for a path_

Once you have set a unique region attribute for all paths, you should be able to interact with every region separately.

<img src="https://github.com/user-attachments/assets/c5e2d4b0-0e5b-4f8f-9e25-3919b69df54b" width="40%"/>

_Example of map with correctly set region attributes_

## Pitfalls/Debugging
Some common missteps happen during the process of adding this structure to a map. These often have simple fixes.
- When I import my map into YAPms, I cannot interact with any of the regions!
    - You are likely missing the `map-type` attribute on your group element, `map-type` is set to something other than "regions", or you have no group at all.
- I can interact with my regions, but clicking on one of my regions changes a different region than the one I clicked!
    - Two of your `<path>` elements have the region attribute set to the same value, or do not have the `region` attribute set at all. This attribute **must** be unique.
- I have a group with the `map-type` property set correctly, but I cannot interact with my regions still!
    - Check that the elements in that group are `<path>` elements specifically. YAPms does not work with other types like `<polygon>`.

## Value attribute

Additionally, for regions to have "value" (e.g, electoral vote counts for a US Presidential map), YAPms relies on each `<path>`/region element having the `value` attribute set. This attribute must be set to a numerical value, and can take on decimal values. Here is an example of attributes for a region worth 12:

![image](https://github.com/user-attachments/assets/502e0c74-9455-4578-a51e-daedbea774a3)

**If you've used a GeoJSON or Shapefile, this attribute should be initialized to 1 for all regions.**

# Part 4: Other Region Attributes
## short-name & long-name
The `short-name` and `long-name` attributes determine how a region is described to a user. The value of `long-name` is used in titles for dialogs like the split and edit dialogs, and the `short-name` attribute is used for the region tooltip.

![image](https://github.com/user-attachments/assets/35ccab51-44b8-4e44-b503-07f85ceedbfa)

_Example of long-name being used_

## disabled & locked
The `disabled` and `locked` attributes determine whether or not a region is the corresponding states:
- "disabled" (Cannot be interacted with and does not contribute to a candidates total)
- "locked" (Cannot be interacted with, but does contribute to a candidates total)

Both attributes can only take on two values, "true" and "false". These attributes can also be modified in the app.

# Part 5: Map metadata
You may have noticed, up to this point, we have not changed any information about the candidates, title, or source of the map. Our map may also have no borders if we made it ourselves. All of these aspects of our map can be customized using more attributes. Configuring these attributes of our map will be the topic of this section.

## Candidates
The default candidates of "Democrat" and "Republican" will not fit for most maps. To customize the name, colors, and default values for candidates on your map:
- Import your map into YAPms
- Modify the candidates using the Candidates dialog as normal
- Open the Custom Map dialog and hit "Export Current Map as SVG". This map will contain your changes.

### Setting the winner of a region
Just like changing information about candidates, changing the winner of a region can also be done in the app. Just simply fill or split the region as you normally would, and then Export Current Map as SVG. If you edit the value of a region, those changes will also be reflected.

## Title
_Note: As of 5/9/2025, the title on the side bar will not update when the map is imported. A fix is in the works._

The title of a map refers to how that map is labeled on the side bar:

<img src="https://github.com/user-attachments/assets/23fbc137-8a0a-4035-89b4-f63896354f94" width="30%"/>

To set this title to a string of your choosing simply set the `title` attribute on the top-level `svg` element in Inkscape.

![image](https://github.com/user-attachments/assets/e9bfe77c-4e47-4854-aab8-774acdd1a6ea)

_Example of setting the `title` attribute_

## Sourcing
_Note: As of 5/9/2025, the sources on the side bar will not update when the map is imported. A fix is in the works._

If you would like to cite sources you used in the creation of your map so that they show up on the side bar, you can do so by setting the `original-source` attribute on the top-level SVG. This property takes an [array](https://www.w3schools.com/js/js_json_arrays.asp) of strings as its value, where each string is a link. For example:

`["https://wikipedia.org", "https://github.com"]`

In YAPms, you should see your sources appear at the bottom of the sidebar.

## Default Mode
When using certain maps, especially in countries that use forms of proportional representation, it does not make sense to fill regions and give all value to one candidate. To address this problem, you can set the `default-mode` property on the top-level SVG element to any mode to make YAPms default to that mode when the map is loaded.

`default-mode` can take on 5 values: "fill", "split", "edit", "disable", and "lock".

## Borders
Sometimes when working with maps, it may be that the original creator of that map did not put any borders between paths. This can make it hard to distinguish between individual regions on a map. A lack of borders is also usually present in maps derived from GeoJSON. You can get an understanding of what this looks like by going into a map on YAPms and setting your Border Width to 0% in the options dialog.

To address this problem, YAPms inserts borders between regions on the fly. This also allows these borders between regions to resize as you zoom in or out. You can tune how large these borders are using two attributes on the top-level `svg` element.

- **auto-border-stroke-width**: How large the borders between regions should be
    - Most maps use 1. For maps with fewer, larger regions, 3 or 5 are decent values.
- **auto-border-stroke-width-limit**: The upper limit for how large this separation can possibly be if you are zoomed out
    - Almost always set to 1/10th of `auto-border-stroke-width`

Values for these two properties must be numerical.

**If you imported a GeoJSON, these properties have already been set to a default value for you. You can still change them.**

## Action Groups
"Action Groups" refer to groups of regions that can be filled in as a group by holding Ctrl+G when you fill one. They are used sparingly in official maps, but the USA counties map is a good example.

Action groups are defined by setting the `action-groups` attribute on the top-level SVG. This property contains the label for the action group you want to set up. For example, "States".

From there, you can assign regions to different groups by setting the `action-groups` attribute on that region to a numerical value corresponding to that group. For example, to put a region in the 4th group, you would set `action-groups` to "4" for that region.

You can define multiple action groups by listing multiple types of groupings separated by a comma. On the top-level SVG, you would set the `action-groups` attribute on the top-level SVG to something like "States,Combined Statistical Areas". Then, to assign a region to the 4th state and the 12th CSA, for example, you would set the `action-groups` attribute for that region to "4,12".