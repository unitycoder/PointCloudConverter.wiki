(WIP)

# GLTF/GLB Exporter Documentation

## CONTENTS

- [Features](#features)
- [Purchase](#purchase)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Using Commandline](#using-commandline)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [FAQ](#faq)

<hr>

### Features
- Easily convert LAS/LAZ files into GLB (GLTF) format
- Use GUI or command line to convert (hybrid application)
- Batch processing with multi-threading
- Additional options for point cloud filtering, scaling, swapping y-z axis, splitting to smaller files and more
- Supports LAS 1.0 to 1.4
- RGB colors : read point cloud RGB colors
- Intensity or Classification color : read point cloud intensity/classification colors (only RGB or Intensity or Classification, not both at the same time currently)
- LAZ header metadata : Exports LAZ header metadata into additional JSON file

### Purchase
GLTF/GLB Exporter is available as a separate plugin for PointCloudConverter (this current repo)<br>
Visit: [https://las2gltf.kelobyte.fi](https://las2gltf.kelobyte.fi/) *50% discount for existing Pointcloud Viewer & Tools users!

## Quick Start
- Once you have installed the converter plugin, you can select GLB Export format
- ![GLB Export format in the dropdown menu](https://github.com/user-attachments/assets/02bbca58-23d5-41c1-ad3b-7a319d0b7eb2)
- Select your LAZ source file (you can download sample file here: https://files.fm/u/658mgracwb )
- Set output folder 
- Adjust settings, Recommended initial settings:
    - [ x ] Auto-Offset, to bring cloud near 0,0,0. 
    - [ x ] Swap Y and Z (because Unity Y is Up)
    - [ x ] Invert X is often required for LAZ to GLB files, otherwise point cloud is mirrored in X axis
- For most clouds, you want [x] Split to grid is disabled, so that you get single file output
- Optional: You can now save your settings into File for later Use, press Export Settings
- Press **Convert** to begin processing
- If you enabled [x] Open output folder, Explorer window is opened (so you can access file easily)

![](https://github.com/user-attachments/assets/f3fcc09b-0b21-4e0b-ad1c-0d0c6bb6e234)

## Installation
- Download main Converter (if you don't already have it) https://github.com/unitycoder/PointCloudConverter/releases ) **Important: Use release "106" or later!**
- Download your GLB plugin (you'll receive serial code & download site link in your email after purchase), unzip it. *Download link: https://las2gltf.kelobyte.fi/download/
- Place unzipped files into "**PointCloudConverterX64/plugins/**" (if plugins folder doesn't exists, create it under pointcloudconverter folder)
- ![](https://github.com/user-attachments/assets/7463b691-a993-4889-a9c0-338c2032f0d9)
- You can browse that folder from this button in GUI:
- ![](https://github.com/user-attachments/assets/0f3c5f97-6fa1-4fae-a785-22f2d1d8d910)
- Video of purchase, installation and basic conversion https://www.youtube.com/watch?v=K9sPYtoOEz8

## Using Commandline
- Check main converter commandline arguments: https://github.com/unitycoder/PointCloudConverter/wiki/Commandline-Arguments
- Or use GUI to setup correct settings and press "Get Arguments" (to get ready to use commandline args)
- Or run: pointcloudconverter.exe -? to get help output
- GLTF specific arguments are:
    - `-exportformat=glb`
    - `-usegrid=true` *if you want to split cloud(s) into multiple files

### Limitations
- Really large files cannot be converted as single glb files (tested: 2.8gb laz file works, 3.8gb laz file doesn't work, need to use split to grid to output multiple files)

## Troubleshooting
### Conversion runs successfully, but there is not output
- Your LAZ file is probably too large. Use [x] Split to grid to output multiple files

### GLTF point cloud color is brighter/lighter than original data
- enable srgb to convert color space (or use -srgb=true from commandline

### My glb cloud is split into multiple files?
- Disable [ ] Use Grid (split to grid) option in converter

## Support
- You can report or view open issues at https://github.com/unitycoder/PointCloudConverter/labels/GLTF%2FGLB (using GLTF label, if its specific to this plugin. Or see all issues, if issue is related to main converter)
- Email support : support @ kelobyte . fi

## FAQ

### Does this work on Mac or Linux?
- No, it is Windows only

### Does it have GUI or Commandline?
- Both, if you run exe without arguments, it opens the GUI.

### I want to request new features
- Comment here https://github.com/unitycoder/PointCloudConverter/issues/45
- Or request by support email

### How get point cloud colors in Blender?
- Use plugin (if doesnt work otherwise)
- Setup Shader (to use color attribute)
![image](https://github.com/user-attachments/assets/e3452f1a-6613-4e0c-babf-0f682492f965)
- Setup Geometry node (to render vertices as points)
![image](https://github.com/user-attachments/assets/a319aae4-59ff-4960-b9f3-9222adbbe929)
