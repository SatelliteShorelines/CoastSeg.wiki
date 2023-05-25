# Extracted Shoreline Settings Guide
Extracting the best shorelines requires understanding the nature of the coastline you want to extract shorelines from. To get the best results it is recommend to not use imagery with a lot of bad pixels (cloudy or no data pixels) and to have the setting `min_length_sl` set to a length in meters that is approximately close to the length of your reference shoreline. We also recommend experimenting with the `min_beach_area` setting to estimate the average area of beach so that only the best extracted shorelines are kept. Extracting the best shorelines take some experimentation with the various settings to get the best extracted shorelines possible.

## Important
****The CRS of the extracted shorelines is stored in the setting `output_epsg`. The `extracted_shoreline_dict.json` will be in this CRS not CRS 4326. ****

The CRS of the extracted shorelines is stored in the setting `output_epsg`. In order for shorelines to extracted they cannot be in the CRS 4326 or 4327, CoastSeg automatically figures out the best CRS based on where the satellite imagery was taken and uses this CRS to extract shorelines. The `extracted_shoreline_dict.json` will be in this CRS. The `extracted_shorelines.geojson` as well as the `config_gdf.geojson` will be in the CRS 4326 to make it easy to quickly visualize the extracted shorelines with geojson.io . 


## Settings

#### `min_length_sl`
This setting stands for the minimum length of shoreline(in meters). This setting is used to filter out smaller contours that do not represent the shoreline. These could be due to noise or artifacts in the image. 

- **Increase the 'min_length_sl' value**: If you find that the extracted shoreline includes a lot of noise or small, unwanted fragments, increasing 'min_length_sl' can help filter out these small, irrelevant contours. However, be careful not to increase it too much, as you might risk ignoring smaller but significant features of the shoreline. In the example image below if you wanted to remove shoreline '2' you would increase the value of 'min_length_sl'.

- **Decrease the 'min_length_sl' value**: If you find that the shoreline extraction is missing small but important details of the shoreline, you might want to decrease this value. This will make the filtering less aggressive and include smaller contours in the output.
![coastseg settings](https://github.com/Doodleverse/CoastSeg/assets/61564689/3b3f65f6-1983-4b88-b69e-273ae3de9b74)

#### `dist_clouds`
This setting is the distance in meters defining a buffer around cloudy pixels where the shoreline cannot be mapped. Clouds and their shadows can interfere with shoreline detection, so this parameter helps to avoid false detections near clouds.

- **Increase the 'dist_clouds' value**: If you find that your shoreline extraction is often affected by the presence of clouds, increasing 'dist_clouds' can help. This will increase the distance buffer around clouds where the shoreline is not mapped. This can be useful in images with large or numerous clouds, where their shadows could affect a larger area.

- **Decrease the 'dist_clouds' value**: If you find that the shoreline extraction is too conservative around clouds and you believe it's missing parts of the shoreline, you could decrease 'dist_clouds'. However, be careful as this may increase the risk of cloud shadows affecting the shoreline extraction. In the example, there is a gap where no shoreline is drawn because of the buffer around the cloud mask in the image. To fix this issue you can decrease the size of the buffer, but be careful as this can cause the model to confuse the cloud mask as part of the shoreline.

![dist_clouds example](https://github.com/Doodleverse/CoastSeg/assets/61564689/9fe35a16-72b1-4414-bf1a-82898d103fba)

#### `min_beach_area`
The 'min_beach_area' is minimum area (in meters²) for an object to be labelled as a shoreline. It is used to filter out small objects that aren't large enough to be classified as a shoreline. It works by removing groups of neighboring pixels of the same type in the image that have fewer than 'min_beach_area' pixels, resulting in a image where only larger shorelines remain.

- **Increase the `min_beach_area` value**: If you find that the image of the beach includes a lot of small, irrelevant fragments (noise or artifacts), you can increase the 'min_beach_area'. This will help filter out these smaller objects. However, be careful not to increase it too much, as you might risk ignoring smaller but significant features of the beach. In the example, you can see some clouds got misclassified as land, if you increase the `min_beach_area` value, this would remove the shorelines around these regions.

- **Decrease the `min_beach_area` value**: If you find that the extracted shoreline is missing small but important details of the beach, you might want to decrease this value. This will make the filtering less aggressive and include smaller objects in the output.

The optimal value for `min_beach_area` can vary significantly depending on the specific imagery and environmental conditions, so it might require some trial and error to find the best value.
![min_beach_area](https://github.com/Doodleverse/CoastSeg/assets/61564689/c0f00f29-f7a7-4ae1-88ca-01e4c16b3e49)

#### `max_dist_ref`

The `max_dist_ref` parameter is used to create a buffer(in meters) around the reference shoreline, where shorelines can be extracted. Only in this region can shorelines be extracted any shorelines found outside of this region are automatically removed.

- **Increase the 'max_dist_ref' value**: If you want to extend the area considered around the reference shoreline, you can increase the `max_dist_ref` value. This can be useful when you expect significant shoreline changes that exceed the current buffer. However, be cautious that increasing this value too much could potentially include areas that are not relevant to the shoreline analysis.

- **Decrease the `max_dist_ref` value**: If you find that the area around the shoreline being considered is too broad and includes irrelevant areas, you might want to decrease this value. This will make the buffer around the reference shoreline smaller, thus focusing the analysis on a narrower region close to the reference shoreline.

The optimal value for `max_dist_ref` can vary significantly depending on the specific imagery, environmental conditions, and the nature of the shoreline changes you are studying. As such, it might require some trial and error to find the best value.


![max_dist_ref example](https://github.com/Doodleverse/CoastSeg/assets/61564689/88e073ec-8283-4fd2-90ff-66427ecab1fb)

####  `cloud_thresh`
The `cloud_thresh` is a percentage, ranging from 0 to 100 that is used as a threshold to filter out images with too many clouds from the satellite imagery.

- **Increase the 'cloud_thresh' value**: If you find that the image contains too many cloudly pixels, and they are negatively affecting your results, you may consider increasing the 'cloud_thresh' value. This will make the filtering more stringent and discard more imagery. However, remember that increasing this value too much could result in discarding useful data and may impact the quality of the results.

- **Decrease the  'cloud_thresh' value**: If you believe that the filtering is too aggressive and potentially useful data is being discarded, you could decrease the  'cloud_thresh' value. This will make the filtering less aggressive and allow more pixels to be included in the analysis. However, be careful as this could mean including more cloudy imagery which may result in a higher number of bad image segmentations and consequently worse extracted shorelines.


#### `percent_no_data`
The `percent_no_data` parameter is used as a threshold to filter out bad pixels from the satellite imagery. These bad pixels could be due to no data (missing or uncollected data) and cloud pixels. This setting is expressed as a percentage, ranging from 0 to 100.

- **Increase the `percent_no_data` value**: If you find that the image contains too many bad pixels, and they are negatively affecting your results, you may consider increasing the 'percent_no_data' value. This will make the filtering more stringent and discard more pixels considered as 'bad'. However, remember that increasing this value too much could result in discarding useful data and may impact the quality of the results. In the example, there isn't enough data to find a good shoreline, so you should always set a high `percent_no_data` value to prevent bad shorelines like this example.

- **Decrease the `percent_no_data` value**: If you believe that the filtering is too aggressive and potentially useful data is being discarded, you could decrease the 'percent_no_data' value. This will make the filtering less aggressive and allow more pixels to be included in the analysis. However, be careful as this could mean including more bad pixels, such as those from cloud cover or missing data, which could impact the accuracy of your results.

Finding the optimal value for 'percent_no_data' can be a balancing act between filtering out as many bad pixels as possible while retaining the good ones. The optimal value can vary significantly depending on the specific imagery and environmental conditions, so it might require some trial and error to find the best value. 
![percent_no_data](https://github.com/Doodleverse/CoastSeg/assets/61564689/e4675b77-54b7-4c9e-95a2-67f2061f90ea)


## CoastSat Extract Shoreline Settings
1. `sand_color`
The 'sand_color' setting is used to select the best model for classifying sand. You can choose one of the following options `default` to use the default model, `dark` for grey/black sand beaches or 'bright' for white sand beaches. This setting is only used by the coastsat shoreline extraction model not the one's used by coastseg in the `unet` notebook.
