## AP_cellraster

This is a raster viewer for Neuropixels data. It assumes certain variable names for Neuropixels data in the workspace, and takes alignment times and groups as inputs. 

**Usage**
Assumes these variables exist in the workspace:
*templates (output from kilosort)
*channel_positions (output from kilosort)
*template_depths (calculated from center-of-mass or otherwise)
*spike_times_timeline (spike_times aligned to timeline)
*spike_templates (output from kilosort)
*template_amplitudes (output from kilosort)

Takes these input variables: 
* align_times: alignment times for rasters (e.g. stimulus onsets), can be cell array of multiple types of alignment (e.g. {stimulus onsets, movement onsets})
* align_groups: groups for each alignment (e.g. stimulus type), can be cell array of group for each alignment (e.g. {stimulus type, movement direction})
* unit_sort: the order of units to go through when using up/down keys (default = depth)

Command:
`AP_cellraster(align_times,align_groups,unit_sort)`



**Usage:**

0. Set path to save alignments (first line in AP_align_widefield)
1. Create master alignment reference ('create_master') from average aligned vfs's from multiple animals
  * Example is already included (master_vfs.mat) at 20.6 um per pixel across 11 mice
  * This also aligns the Allen CCF to the master vfs
![test image](https://github.com/petersaj/AP_scripts_cortexlab/blob/master/wiki/test.jpg)