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

**GUI**

The GUI displays each unit by depth (dots on left), the waveforms, the PSTH, the raster, plot, and the template amplitude over time (to see if the cell was affected by drift or was active only at certain times in the recording).

Controls and examples: 
* up/down arrow keys, or click on dot on the left-hand plot to view a unit
![single cell](https://github.com/petersaj/AP_scripts_cortexlab/blob/master/wiki/cellraster/singlecell_example.png)