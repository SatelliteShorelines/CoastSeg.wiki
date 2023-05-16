# How Transect Extracted Shorelines Intersection Works
CoastSeg uses this function from coastsat, `compute_intersection_QC` to compute the intersection between 2D mapped shorelines and the provided transects to produce a quality-controlled time-series of shoreline change. See the original documentation on the [CoastSat repository].(https://github.com/kvos/CoastSat/blob/master/example_jupyter.ipynb)

## Detail Explaination of `compute_intersection_QC`
For each transect, it stores the standard deviation, median, maximum, minimum, and number of intersection points with for each shoreline. For each shoreline, it computes a rotation matrix for the transect, calculates the point-to-line distance between the shoreline points and the transect (aka the `along_dist`), and determines the shoreline points that are close to the transect. It then changes the base to shore-normal coordinates, removes points that are too far landwards relative to the transect origin determined by the `min_chainage` parameter, and computes the standard deviation, median, maximum, minimum, and number of the intersections.
Finally, it applies quality control on the intersections using dispersion metrics (standard deviation and range), decides what to do with the intersections with high dispersion based on the settings, and returns the median intersection for each transect.

# **Function Parameters:**

- `min_points`: This is the minimum number of shoreline points required to calculate an intersection. If the number of points is below this threshold, the function will return NaN (Not a Number) for that intersection. 

- `along_dist`: This is the alongshore distance (in meters) within which to calculate the intersection. The function will only consider shoreline points within this distance from the transect for the intersection calculation. This is the distance from the transect to the shoreline points.

- `max_std`: This is the maximum acceptable standard deviation (in meters) for the shoreline points when calculating the median intersection. If the standard deviation of the points is above this value, the function will return NaN if in 'nan' mode or if in 'max' mode the maximum intersection will be returned. 

- `max_range`: The maximum range (in meters) allowed for the shoreline points when calculating the median intersection. If the range is larger than this, the function may return NaN or use the maximum intersection, depending on other settings.

- `min_chainage`: The furthest landward distance (in meters) from the transect origin that an intersection is accepted. Beyond this point, the function returns NaN for the intersection.

- `prc_multiple`: This is the percentage used in 'auto' mode to switch from returning NaN to returning the maximum intersection. If the percentage of data points where the standard deviation is larger than `max_std` is above this value, the function will switch to returning the maximum intersection.


- `multiple_inter`: This is the mode for handling intersections with high dispersion (i.e., large standard deviation or range). It can take one of three values: 'auto', 'nan', 'max'. In 'auto' mode, the function will switch from returning NaN to returning the maximum intersection if a certain percentage of data points have a standard deviation larger than max_std. In 'nan' mode, the function will always return NaN for intersections with high dispersion. In 'max' mode, the function will always return the maximum intersection for such intersections.

The `multiple_inter` setting helps to deal with multiple shoreline intersections along the same transect. This is quite common, for example when there is a lagoon behind the beach and the transect crosses two water bodies. The function will try to identify this cases and the user can choose whether to:

'nan': always assign a NaN when there are multiple intersections.
'max': always take the max (intersection the furthest seaward).
'auto': let the function decide transect by transect, and if it thinks there are two water bodies, take the max.
If 'auto' is chosen, the `prc_multiple` parameter will define when to use the max, by default it is set to 0.1, which means that if 10% of the time-series show multiple intersections, then the function thinks there are two water bodies.



# Guidance for Modifying Parameters
The following tips should provide you with an intuition for how to best modify the parameters based on the complexity of your shorelines. Remember that these are just starting points. Fine-tuning these parameters requires understanding your specific data and the trade-offs between including more points for robustness and excluding outliers for precision. Always visually inspect your results to ensure they make sense.


Sure, here's a guideline for how to adjust each parameter in the settings dictionary based on the complexity of your shoreline:
- `along_dist`: This parameter defines the alongshore distance within which to calculate the intersection. If your shoreline is more complex and irregular, you may need to increase this value to capture more points for intersection calculation. However, be aware that larger values might also include more irrelevant points, so it's about finding a balance. Decreasing this parameter might be useful when the shoreline is simple, straight, and without significant alongshore variability. A smaller along_dist value would restrict the intersection calculation to points closer to the transect, reducing potential noise from farther points.

- `min_points`: This is the minimum number of shoreline points required to calculate an intersection. If your shoreline is complex and scattered, you might need to reduce this number to ensure that some intersections can be calculated. However, be cautious because a lower number might lead to less reliable intersections. Ff you have have ample and dense shoreline data points and want to make sure that the intersection is calculated based on a substantial number of points for robustness you might want to increase this value. This could be the case for well-sampled or highly detailed shoreline datasets.

- `max_std`: This is the maximum standard deviation allowed for the shoreline points when calculating the median intersection. A complex shoreline with a lot of variability might necessitate a higher `max_std` value. However, a larger `max_std` might also lead to the inclusion of more outliers, so use this parameter carefully. You might want to decrease this value when the intersections are based on a group of shoreline points that are close to each other in the cross-shore direction, ensuring a more precise median intersection. This could be beneficial when the shoreline data are of high quality with limited cross-shore variability.

- `max_range`: This is the maximum range allowed for the shoreline points when calculating the median intersection. For a complex, irregular shoreline, a larger `max_range` might be required. However, as with `max_std`, a larger `max_range` could also introduce more dispersion in the intersection points. Similar to 'max_std', you might want to decrease this value to ensure a more precise median intersection when the shoreline data are of high quality with limited cross-shore range. Decreasing 'max_range' will exclude intersections that are based on points with a large range in the cross-shore direction.

- `min_chainage`: This parameter defines the furthest landward distance from the transect origin that an intersection is accepted. If your shoreline has a lot of landward variation or recesses, you might need to increase this value. However, this could also increase the risk of including irrelevant points landward of the actual shoreline. Decreasing this parameter might be useful when the shoreline does not have significant landward recesses and users want to exclude points that are too far landward of the transect origin. This could help avoid irrelevant points from impacting the intersection calculation.

- `multiple_inter`: This parameter defines the method for handling intersections with high dispersion. If your shoreline is complex, the `auto` mode might be beneficial as it automatically decides whether to use NaN or the maximum intersection based on the percentage of points exceeding `max_std`.

- `prc_multiple`: This is the threshold used in `auto` mode to switch from NaN to the maximum intersection. If your shoreline is complex and you're using the `auto` mode, you might need to adjust this value based on the specific dispersion characteristics of your data.



