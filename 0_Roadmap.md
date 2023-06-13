## :red_car: Roadmap

The current [CoastSat](https://github.com/kvos/CoastSat) workflow might be summarized thus:

![CoastSatFlow(2)](https://user-images.githubusercontent.com/3596509/153914900-017b02a6-f634-45b4-b1fd-5c66c4d6a1c3.jpg)

In a nutshell, CoastSeg will provide an alternative workflow in a web browser that attempts to streamline the CoastSat workflow, as well as provide additional functionality

![](https://user-images.githubusercontent.com/3596509/153467309-1583e449-1930-462b-815b-2bd37ee68928.png)

## :earth_americas: CoastSeg RoadMap

The CoastSeg team has decided to split the CoastSeg development plan into 2 phases. The first phase has been building up the core functionality of coastseg and the second phase will be characterize by adding advanced functionality as well as performance enhancements.

### Version 1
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

### Version 2 ( Under Development)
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





### :waxing_crescent_moon: Module 2: image quality control (QC)

Satellite imagery is subject to various sources of noise, and cloud masking is not always optimal. Therefore some manual weeding of data is often necessary. This module will therefore facilitate image QC. At first, it will be a semi-automated tool. In time, we hope it could be a fully automated tool, using Machine Learning to flag good (usable) and bad (unusable) imagery.

In the initial manual version, the program will load each image one-by-one and the user decides to keep or discard the image. This app should keep track of the images that are labeled good and bad, so we can train automated processes to do this QC for us. This should be only for the preprocessed jpeg imagery, not the tiff imagery. This could be useful for a many other applications outside of CoastSeg.

### :first_quarter_moon: Module 3: image segmentation using pre-trained models for shoreline detection

This module is just a graphical interface for applying existing deep learning models to imagery for the purposes of shoreline detection

1. User selects a pre-trained segmentation model from [Segmentation Zoo](https://github.com/Doodleverse/segmentation_zoo) using a dropdown menu
2. User calls [Segmentation Gym](https://github.com/Doodleverse/segmentation_gym) functionality to merge data bands (if necessary) and create npz format inputs for the segmentation model
3. User applies model to all filtered imagery (see QC module above)
4. Optionally, user interactively refines segmentation by selecting different or more models to ensemble until they are satisfied with the result
5. Outputs could replace the segmentation outputs of coastsat, or they could be cleverly combined as an ensemble prediction
6. create cloud-optimized geotiffs (COGs) of the label images (model outputs)

### :waxing_gibbous_moon: Module 4: Satellite-derived Shorelines

This module is just a graphical interface for existing CoastSat functionality, with some additional options for loading pre-made transects or interactively re-defining transects

1. Load transects for the ROIs in a session, or allow the user to draw/redraw transects interactively through the browser
2. Use CoastSat functionality to extract shorelines from transects
3. Apply CoastSat tidal corretions using the FES global tide model: estimate tide for each transect and timestamped image and apply the horizontal correction to each waterline (defined as the location of the waters edge) to convert to a shoreline (where the beach intersects mean sea level, obtained by tidal correction)
4. Apply CoastSat.slope to compute slopes and refine shoreline estimates
5. CoastSeg might also be used to interactively remove bad shoreline estimates
