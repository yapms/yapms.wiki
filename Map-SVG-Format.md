This wiki will describe the format of YAPms SVGs.

## Format
```svg
<svg id="testing-map">
<g class="regions" id="areas">
  <path region="al" short-name="al" long-name="Alabama" value="9" />
</g>
<g class="region-buttons">
  <rect for="ma" />
</g>
<g class="region-texts">
  <text for="oh" />
</g>
</svg>
```

# Classes
## regions
Contains the shape data for all regions.
* region: Used to track the region
* short-name: Displayed by the YAPms interface.
* long-name: Displayed by the YAPms interface.
* value: The point value that the region will add to a candidate.
## region-buttons
Contains buttons for regions. When a button is clicked, it will act the same as clicking the region itself. Generally these are used for very small regions.
* for: The for property must match the class property of the region.
## region-texts
Contains text that should be displayed over a region or region button. These will not be clickable, and all click actions will go through the text.
* for: The for property must match the class property of the region.