# Timeseries of Shoreline Change Along Transects
Once the 2D shorelines are extracted from the satellite imagery a function is run to intersect the shoreline points with each transect. The intersection process operates by taking the standard deviation of all nearby shoreline points then transforming this point to be along the transect. This intersection point is saved for the date shoreline was detected and transect ID it intersected with. 

The intersections of the shoreline and transects are saved to the following files:
1. `transect_time_series.csv`: contains the dates x transect ids
2. `transect_time_series_merged.csv`: contains the following columns:
,dates,x,y,transect_id,cross_distance,shore_x,shore_y
   - `dates`: The date of each detected shoreline
   - `x`,`y` : The transect seaward point
   - `transect_id`: The transect id
   - `cross_distance`: The distance away from the transect origin the shoreline intersection was detected (landward if negative)
   - `shore_x`,`shore_y`: The shoreline intersection points along the transect
3. `transect_time_series_points.geojson`: contains the intersection points for each date along each transect 
4. `transect_time_series_vectors.geojson`: contains the shorelines vectors for each date along each transect 

![transect_timeseries_creation_1](https://github.com/Doodleverse/CoastSeg/assets/61564689/b5963bba-bbc6-4460-a804-68ca393e47cc)

