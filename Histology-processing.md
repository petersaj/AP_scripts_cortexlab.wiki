# Aligning histology to CCF

Dependency repository: https://github.com/cortex-lab/allenCCF
(and Allen CCF atlas)

All functions are listed in the 'demo_histology_pipeline.m' file.

## Histology preprocessing

### AP_process_histology
```matlab
AP_process_histology(im_path); % If size information in the OME-TIFF metadata, resize to CCF scale
AP_process_histology(im_path,resize_factor); % For user-specified resizing
```
1) Downsample and white-balance slides

Colors will be automatically white-balanced, user indicates color of each channel

![test image](https://github.com/petersaj/AP_scripts_cortexlab/blob/master/wiki/histology/AP_process_histology_1.png)

2) Extract slice images from slides

Select slices to extract and save: 
- slices will be automatically detected, left-clicking will select that slice
- right-clicking will draw a manual region to extract
- left-clicking on an existing selected region will unselect it
- spacebar moves to the next slide. 
![test image](https://github.com/petersaj/AP_scripts_cortexlab/blob/master/wiki/histology/AP_process_histology_2.png)
