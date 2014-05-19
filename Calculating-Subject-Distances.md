This section explains how to use the `connectir_subdist.R` command. This tool attempts to characterize  individual differences in whole-brain functional connectivity patterns for each brain unit (voxel or parcellation). We will first explain the gist of what the command does and then go into how to run it.

## What Does It Do?

This command encompasses two levels of calculations. **First**, for each participant, we compute all the possible connections in the brain as correlations between pairs of voxels or parcellations (i.e., a connectome). Instead of examining the whole connectome at once, we will parse through a relevant set of features, namely each voxels (or parcellations) connectivity with the rest of the brain. We refer to these set of connections as a whole-brain connectivity map or connectivity pattern. **Then**, at each voxel, we calculate the distance (e.g., one minus correlation) between pairs of participant whole-brain connectivity maps, resulting in a distance matrix. **Note** that to save memory, we compute connectivity maps and distance matrices in blocks of voxels. The distance matrices are all saved in one big file onto the disk.

## How Do I Run It?

You will need a few input files to run `connectir_subdist.R`. In addition, you will likely need lots of RAM.

* File with paths of 4D functional files in standard space (can be nifti or text files)
* Brain mask file where each voxel is present in all the participants (only required if functionals are nifti files)
* Background image (this should be in the same space if input is nifti otherwise should be the nifti files that you want to project into)

### Advice

If you have lots of participants (N > 100), then I might recommend using parcellation units instead of voxelwise. If you do stick with voxelwise data, I would suggest 4mm data. In our previous work, we found similar results to voxelwise data (4mm) with as few as 50 parcellations and the most similar results with 800 parcellations. Thus, if you are looking for exploratory analyses, then brain parcellations might be your avenue to success.
