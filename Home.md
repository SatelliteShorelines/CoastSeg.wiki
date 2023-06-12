
![official_coastseg_logo](https://user-images.githubusercontent.com/61564689/212394936-263ec9fc-fb82-45b8-bc79-bc57dafdae73.gif)
</br>

## Table of Contents 
- [Helpful Guides to the Wiki](#helpful-guides-in-the-wiki)
- [Highlights](#highlights)
- [Quick Start](#quick-start)  
- [Installation Instructions](#installation-instructions)
- [How to Use CoastSeg](how-to-use-coastSeg)
## Useful Links
- [Discussion](https://github.com/SatelliteShorelines/CoastSeg/discussions)
- [Contribution Guide](https://github.com/SatelliteShorelines/CoastSeg/wiki/Contribution-Guide)

## What is CoastSeg?
Coastseg stands for Coastal Segmentation, it is an interactive jupyter notebook for downloading satellite imagery with [CoastSat](https://github.com/kvos/CoastSat) and applying image segmentation models to satellite imagery. CoastSeg provides an interactive interface for drawing Regions of Interest (ROIs) on a map, downloading satellite imagery, loading geojson files, extracting shorelines from satellite imagery, and more.

- A mapping extension for [CoastSat](https://github.com/kvos/CoastSat) using [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models.
- An interactive interface to download satellite imagery using CoastSat from Google Earth Engine
- An interactive interface for extracting shorelines from satellite imagery
- An interactive interface to apply segmentation models to satellite imagery

![gif of map with rectangles on it](https://github.com/SatelliteShorelines/CoastSeg/blob/main/docs/gifs/generate_rois_and_display_area.gif)

CoastSeg is a web browser tool for framing satellite image data extraction problems

* It is an interactive mapping extension for [CoastSat](https://github.com/kvos/CoastSat) using [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models
* CoastSeg facilitates satellite-derived shoreline mapping using [CoastSat](https://github.com/kvos/CoastSat) functionality, in a web-browser for greater interactivity and data visualization options, providing a web mapping interface to prepare data downloads, view data, analyze segmentation outputs, and subsequent analyses
* CoastSeg also facilitates the application of [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models for customized mapping of coastal landscapes, using deep learning based image segmentation on coastal satellite imagery

## Highlights

1. CoastSeg will interface with, and extend the functionality of, [CoastSat](https://github.com/kvos/CoastSat) and [CoastSat.Slope](https://github.com/kvos/CoastSat.slope) by
   - facilitating deep learning based image segmentation on coastal satellite imagery, and
   - providing a web mapping interface to prepare data downloads, view data, analyze segmentation outputs, and subsequent analyses

The hope is to provide a standardized workflow that does not involve external processes such as a GIS or file browser, so analysis can be carried out on a cloud computer, among other potential advantages.

2. CoastSeg will facilitate the application of [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) models for deep-learning-based image segmentation on geospatial imagery with a web mapping interface. Our hope is that the use of deep learning models would facilitate custom mapping of coastal features beyond the current scope of [CoastSat](https://github.com/kvos/CoastSat).

3. CoastSeg will eventually facilitate custom image segmentation and mapping, by helping implement models that you have trained using [Segmentation Gym](https://github.com/Doodleverse/segmentation_gym) and [Doodler](https://github.com/Doodleverse/dash_doodler) models
 








