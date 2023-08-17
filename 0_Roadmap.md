## :earth_americas: CoastSeg RoadMap

The CoastSeg team has decided to split the CoastSeg development plan into (at least) 2 phases. The first phase, called V1 for Version 1, has been building up the core functionality of coastseg and the second phase, V2, will be characterize by adding advanced functionality as well as performance enhancements.

### Version 1 (Planned release: September, 2023)

'Core functionality' means:

a) Replicating [CoastSat](https://github.com/kvos/CoastSat) methods for image downloading, shoreline extraction and tidal correction (and often making improvements to these processes along the way) within a web-accessible and "servable" jupyter notebook

b) Additional workflow components that aid experimentation, project framing, and adoption of standardized, reproducible workflows. These include linked databases and workflow 'sessions' for hyperparameter experimentation.

c) Provision of additional/alternative shoreline mapping workflows using deep-learning-based image segmentation models (trained using [Gym](https://github.com/Doodleverse/segmentation_gym) and served via [Zoo](https://github.com/Doodleverse/segmentation_zoo))

We track progress using the [project board](https://github.com/orgs/Doodleverse/projects/5/views/2) and in [issues](https://github.com/Doodleverse/CoastSeg/issues).

#### Major features:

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


### Version 2 (Planned release: January, 2024)

Will provide 'additional functionality', which can be categorized as follows:

a) More performant shoreline extraction: the goal is fast and accurate shoreline extraction, with known errors. Key goals include 1) outlier detection, 2) faster shoreline extraction, and 3) improved shoreline detection in more diverse settings, e.g. ice, marsh and other vegetation, rocky cliffs, gravel beaches, etc

b) Improved imagery: the goal is to use ML to enhance imagery, where possible. Key goals include 1) image super-resolution, 2) image inpainting, and 3) automated image registration

c) Additional image sources. The initial focus will be on integrating with Planet Labs' Planetscope (3-m) imagery

A major goal is to incorporate more data-driven approaches to shoreline detection using Machine Learning sub-components. We track progress using the [project board](https://github.com/orgs/Doodleverse/projects/5/views/2) and in [issues](https://github.com/Doodleverse/CoastSeg/issues). If you have an idea for a new feature not listed here, please get in touch!

#### Major features:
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




