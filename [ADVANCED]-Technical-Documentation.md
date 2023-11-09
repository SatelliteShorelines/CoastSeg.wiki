# Technical Documentation For Coastseg
This page is dedicated to hosting all the technical documentation for coastseg it is intended for contributors and developers of coastseg.

## Scripts
-----
This section is dedicated to technical documentation related to all the available scripts.
### Merge Shorelines Script
This script is used to merge extracted Shoreline sessions together. This flow chart outlines the general steps needed to merge two or more extracted Shoreline sessions together. Things become much more complicated when multiple ROIs overlap as each set of overlapping shorelines that are on the same date must be merged together then added back to the original data frames where the rest of the shorelines that occur on the same dates will be merged.
![Merge Shorelines_transparent drawio](https://github.com/Doodleverse/CoastSeg/assets/61564689/be8e07da-16b5-4c77-985c-20ca2658f92c)


## Behavior Diagrams
---
### CoastSegMap and Map_UI Interaction
This diagram shows how coastseg_map creates all the possible objects that can be on the map such as ROIs, reference shorelines, a bounding box, etc. and interacts with all the widgets located within map_ui. 
![coastseg_map_ui_interaction](https://github.com/Doodleverse/CoastSeg/assets/61564689/74c524dd-2ea4-4e01-a124-32b475c38d83)

### Bounding Box Behavior
This diagram shows what occurs when a user uploads a bounding box from a file, draws a bounding box on the map, or erases is a bounding box on the map.

![CoastSeg components-BBox drawio](https://github.com/Doodleverse/CoastSeg/assets/61564689/7677fdc2-c4cb-4b89-8767-91f10bfb918e)
