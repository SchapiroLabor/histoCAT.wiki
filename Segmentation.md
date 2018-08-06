# Segmentation Overview

Segmentation was performed using [Ilastik](http://ilastik.org) and [CellProfiler](http://cellprofiler.org). Ilastik was used to classify pixels into three classes (nuclei, membrane, and background) and to generate probability maps. CellProfiler was used to segment probability maps to generate segmentation masks.

A detailed description on how to combine Ilastik and CellProfiler can be found on the [CellProfiler blog](https://blog.cellprofiler.org/2017/01/19/cellprofiler-ilastik-superpowered-segmentation/).

For further details follow the Imaging Mass Cytometry specific segmentation pipeline developed by Vito Zanotelli: [A flexible image segmentation pipeline for heterogneous multiplexed tissue images based on pixel classification](https://github.com/BodenmillerGroup/ImcSegmentationPipeline)

# [CellProfiler](http://cellprofiler.org) Basic Pipeline
![Pipeline Overview](https://drive.google.com/uc?export=download&id=0B3vcSnVOw41leWFUejVKY0p4YXM)

### [IdentifyPrimaryObjects](http://cellprofiler.org/manuals/current/IdentifyPrimaryObjects.html)
This module can be used to detect cell nuclei

### [ImageMath](http://cellprofiler.org/manuals/current/ImageMath.html)
This module can be used to combine multiple membrane markers for improved segmentation of highly multiplexed images. An automatic single cell segmentation on highly multiplexed tissue images was proposed and applied [here](http://onlinelibrary.wiley.com/doi/10.1002/cyto.a.22702/abstract;jsessionid=AA8D1BDFD98C22FEE068C51885E33922.f02t03).

### [IdentifySecondaryObjects](http://cellprofiler.org/manuals/current/IdentifySecondaryObjects.html)
This module can be used to detect cell membrane

### [IdentifyTertiaryObjects](http://cellprofiler.org/manuals/current/IdentifyTertiaryObjects.html)
This module can be used to detect cytoplasm by subtracting nuclei and membrane mask.

### [MaskObjects](http://cellprofiler.org/manuals/current/MaskObjects.html)
This module extracts the selected mask. In our case, the cell outlines are extracted and converted to an object.

### [ConvertObjectsToImage](http://cellprofiler.org/manuals/current/ConvertObjectsToImage.html)
This module converts objects to an image. We use "uint16: Assigns each object a different number, from 1 to 65535 (the numbers that you can put in a 16-bit integer) and numbers all pixels in each object with the object's number. This format can be written out as a .mat or .tiff file if you want to process the label matrix image using another program."

### [SaveImages](http://cellprofiler.org/manuals/current/SaveImages.html)
This module saves the image as .tiff or .mat