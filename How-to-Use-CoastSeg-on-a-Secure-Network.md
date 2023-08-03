To use coastseg on a secure network you need to add the location of the certification file for your network in the `certifications.json` file.

## Step by Step Guide
1. Open the `certifications.json` file

      This file is located in the main CoastSeg directory 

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

![configuation_json](https://github.com/Doodleverse/CoastSeg/assets/61564689/fedfa2f7-8c83-4080-b55b-481514d4e40a)

2. Modify `cert_path` to have the full path to your cert file.
- Windows Users: Make sure to replace each `\` with  `\\`

 Here is an example of the full path to a cert file.

<img width="700" alt="image" src="https://github.com/Doodleverse/CoastSeg/assets/61564689/fdd61b34-b3a4-4105-be93-1284c9ec56da">



3. That's it. You're done! 🎊 

