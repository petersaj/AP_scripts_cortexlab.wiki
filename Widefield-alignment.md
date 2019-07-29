## AP_align_widefield

**Usage:**

0. Set path to save alignments (first line in AP_align_widefield)
1. Create master alignment reference ('create_master') from average aligned vfs's from multiple animals
  * Example is already included (master_vfs.mat) at (10.6?) um per pixel across 11 mice
  * This also aligns the Allen CCF to the master vfs
2. Across-day align ('new_days') using vasulature from all days of one animal
  * Days roughly rigid aligned
  * User selects largest stable area to use as alignment reference
  * User-defined area affine aligned
3. Across-animal align ('new_animal) using the aligned average vfs from new animal
  * Animal vfs aligned to the master vfs
4. Apply saved alignments to any images (specifying animal and day source)
  * Regular usage after creating and saving alignments

(readme in progress)
![test image](https://github.com/petersaj/AP_scripts_cortexlab/blob/master/readme/test.jpg)