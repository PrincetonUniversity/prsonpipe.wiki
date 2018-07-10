There are 2 options available for ROI analyses. One is SPM12W based, and can be
run after a subject level glm. The other is meant for resting state data and
should run after preprocessing. The SPM12W second level ROI analysis scripts are
in `scripts/group_level/roi`. The resting state scripts are in 
`scripts/sub_level/roi`.

## Getting ROIs

### masks

If you have an ROI mask, you should put it inside `auxil/roi_masks` in a directory
named for the map's source. You'll see one directory already in there: `yeo2011`.
If you want to use ROIs based on 
[Yeo et al.'s parcellation](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation_Yeo2011)
you can generate those using the `generate_yeo_rois` script inside the ROI script
directory. This script will create ROI masks that are matched in dimensions to
the TPM volume in SPM12. This is the same volume that epi's are matched to if you
used DARTEL for normalization. If you normalized to a different reference volume,
you can change the refvol variable inside the script to point to this volume. One
of your anatomicals normalized to MNI space works here as well.

The masks will appear in the `auxil/roi_masks/yeo2011` directory.

### SPM12W files

If you are using SPM12W's ROI analysis, you can provide a list of coordinates
and sizes instead of masks. These can be provided in csv files inside 
`auxil/roicsv`. For these analyses, you'll provide a spec file with your ROI spec
and a vars file with condition info for each subject. See the
[SPM12W tutorial data](https://github.com/wagner-lab/spm12w/tree/master/tutorial_data/auxil/roicsv)
for examples. In the spec file, you can either provide x,y,z,size for each ROI,
or a path to a file.

## SPM12W ROI analysis

This analysis can be done on any task that you successfully put through a subject
level glm. The steps to perform this analysis are similar to the subject level glm:
fill out a (copy of) the par_roi.m file and run `bash run_roi_SPM12W -p par_roi_TSK.m`.

Make sure you have the spec and vars files in `auxil/roicsv` before you run it.
See examples at the [SPM12W github](https://github.com/wagner-lab/spm12w/tree/master/tutorial_data/auxil/roicsv)


## Resting state analysis

This analysis should be run on preprocessed resting state data. 
Complete the `rest.par` parameter file and run `run_rest_FSL`. This will perform
some additional preprocessing steps, like bandpass filtering, extracting white matter
and CSF time course data, and creating masks (in `sbatch_rest_preglm_FSL`). 
Then it will run a subject level glm analysis with only nuisance regressors using
FSL (in `sbatch_rest_glm_FSL`). Finally, it will extract time courses from the
residuals of the GLM with nuisance regressors for each 
ROI in the subdirectory of `auxil/roi_masks` that you specified in your rest.par file.