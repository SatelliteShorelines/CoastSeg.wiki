# CoastSeg API Guide

This guide provides instructions on how to use the CoastSeg API to download imagery, extract shorelines, and apply tide correction. 

## Prerequisites

- Ensure you have the CoastSeg conda environment set up and activated. If not, please follow the setup instructions provided in the CoastSeg documentation.
- Download the tide model required for tide correction. You can find instructions and download links [here](https://github.com/Doodleverse/CoastSeg/wiki/09.-How-to-Download-and-clip-Tide-Model).

## Running the Script

1. **Activate the CoastSeg Conda Environment:**
   Open your terminal and activate the CoastSeg conda environment by running:
   ```bash
     conda activate coastseg
   ```
2. **Launch the Script**
- Navigate to the directory containing your script and run:
```bash
     python 1_download_imagery.py
```
The script performs the following actions:
 - Initializes the Google Earth Engine.
 - Downloads imagery based on specified regions of interest (ROIs).
 - Extracts shorelines from the downloaded imagery. 
 - Optionally applies tide correction (uncomment the tide correction section if needed).
3. **Understanding the Script Output:**
- The script will download imagery to the specified data folder.
- Extracted shorelines will be saved in the session's directory.
- Check the terminal for logs and messages indicating the progress and completion of tasks.
## Applying Tide Correction (Optional)
To apply tide correction:

1. **Ensure you have downloaded the tide model as per the prerequisites.**

2. **Uncomment the tide correction section in the script:**
```python
# coastsegmap.compute_tidal_corrections(roi_ids, beach_slope, reference_elevation)
```
Replace beach_slope and reference_elevation with the appropriate values for your region of interest.
3. **Re-run the script after uncommenting and modifying the tide correction section.**

Remember, tide correction is optional and should be applied based on your specific requirements and the characteristics of the imagery and region of interest.

