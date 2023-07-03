# How to Use CoastSeg on a Secure Network

To use coastseg on a secure network you need to add the location of the certification file for your network in the `certifications.json` file.
1. Open the `certifications.json` file

      This file is located in the main CoastSeg directory 

![configuation_json](https://github.com/Doodleverse/CoastSeg/assets/61564689/fedfa2f7-8c83-4080-b55b-481514d4e40a)
2. Modify `cert_path` to have the full path to your cert file.

      Here is an example of the full path to a cert file.


3. That's it. You're done! 🎊 

```
├── CoastSeg
│   ├── src
│   |  |_ coastseg
│   |  |  |_ __init__.py
│   |  |  |_bbox.py
│   |  |  |_roi.py
|
|___data
|    |_ <data downloaded here> # automatically created by coastseg when imagery is downloaded
|
|
|___certifications.json  *This is the file you need to modify*

```