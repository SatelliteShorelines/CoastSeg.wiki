## :earth_americas: CoastSeg RoadMap

The CoastSeg team has decided to split the CoastSeg development plan into 2 phases. The first phase has been building up the core functionality of coastseg and the second phase will be characterize by adding advanced functionality as well as performance enhancements.

### Version 1
---
* Global Reference Shorelines
   - CoastSeg provides a database of reference shorelines that are automatically downloaded
* Transects for the US
   - CoastSeg provides transects for most of the US
* Fast Batch Image Downloading
   - CoastSeg allows users to quickly download imagery in batches for multiple sites at a time
* Session System for saving progress
   - CoastSeg allows users to save sessions that save their progress after downloading imagery or extracting shorelines
   - CoastSeg's session system allows users to share sessions and downloaded data with other users
* New Models
   - 4 class RGB Segformer
   - 4 class RGB Res-U-Net
* Image Filtering
   - CoastSeg allows users to filter out images by the percentage of black pixels in the image for shoreline extraction
- CoastSeg allows users to filter out images by placing images into a bad directory to not use them for shoreline extraction
* Image Filtering
   - CoastSeg implements all the coastsat image filters for shoreline extraction including removing small objects
* Image Sources
   - LandSat 30m
   - Sentinel 10m
* Global Tide Integration (under development)
   - CoastSeg will soon provide users with the ability to provide automatic tidal corrections by integrating the pyTMD model
   -  estimate tide for each transect and timestamped image and apply the horizontal correction to each waterline (defined as the location of the waters edge) to convert to a shoreline (where the beach intersects mean sea level, obtained by tidal correction)

### Version 2 ( Under Development)
---
* Faster Shoreline Extraction 
* Faster Image Segmentation
* Faster Batch Image Downloading
* New Models
   - 4 class B+NIR+SWIR Segformer
   - 4 class NDWI Segformer
   - 4 class MNDWI Segformer
* Image Filtering
   - Automated : metric comparison with base image
   - Automated : Machine Learning model Sniffer 🐕 designed to sort bad imagery out 
- CoastSeg allows users to filter out images by placing images into a bad directory to not use them for shoreline extraction
* More Shoreline Filter for Shoreline Extraction
   - vertex simplification
   - outliers based on time-average shoreline
   - discontinuous shorelines
* Image Sources
   - Planet 3m
* Super Resolution
* Image Registration
* Image Inpainting - Stable Diffusion
* Docker container
* New Frontend?
   - Goal to move away from jupyter potentially for better performance and hosting

## :red_car: Roadmap

The current [CoastSat](https://github.com/kvos/CoastSat) workflow might be summarized thus:

![CoastSatFlow(2)](https://user-images.githubusercontent.com/3596509/153914900-017b02a6-f634-45b4-b1fd-5c66c4d6a1c3.jpg)

In a nutshell, CoastSeg will provide an alternative workflow in a web browser that attempts to streamline the CoastSat workflow, as well as provide additional functionality

![](https://user-images.githubusercontent.com/3596509/153467309-1583e449-1930-462b-815b-2bd37ee68928.png)

