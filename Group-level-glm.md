After the subject level glm completed successfully, you can run a second level glm.
There are currently two options at this step: SPM12W's 'rfx' or a TFCE corrected
one- or two-sample t test.

## SPM12W RFX

This uses the same parameter file as the first level glm script. There are a couple
of variables at the bottom of this file under 'RFX specification' that are used
only in this step. Those should contain the rfx name ('rfx_TSK') and the names of
the conditions you want second level contrasts for. 

You run this just like you did the first level analysis: 
`bash run_rfx_SPM12W -p par_glm_TSK.m`. The script should be able to find the 
parameter file in the subject level glm directory, so you don't have to copy it.
This launches a job that outputs an uncorrected one sample t test for each of the 
contrasts you chose in the pfile and stores those in `analysis/<user>/rfx/rfx_TSK`.

## TFCE corrected

You can also use scripts built with FSL's [randomise](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/Randomise)
to run a one or two sample TFCE corrected t test.

To do this, complete the `tfce.par` parameter file (copy it and add the task name,
like in the subject level glm). The contrast_list file should be a text file with
each con file and its name separated by a space. For example:
```
con_file name
ess_0001.nii "effects of interest"
con_0002.nii "allVSbaseline"
con_0003.nii "centerVSbaseline"
con_0004.nii "cueVSbaseline"
con_0005.nii "congruentVSbaseline"
con_0006.nii "incongruentVSbaseline"
con_0007.nii "cueVScenter"
con_0008.nii "incongruentVScongruent"
```
 
The subject level glm script generates this file for you. 
You can copy the `contrast_list.txt` file from any subject's
subject level glm directory (make sure to label it with the task name if you 
have multiple tasks) to the scripts/group_level/glm directory and put that file's
name in the tfce.par file as the contrast_list. Comment out or delete the lines
with contrasts that you don't need second level analyses for. This is important,
since it can save you hundreds of launched jobs (at 10,000 permutations, 200 jobs
are launched for each contrast).

If you're running a two sample test, you also need to provide a mapping of subjects
to condition (you can skip over this if you're only doing a one sample test). 
This is the group_list variable in the parameter file. This file
contains each subject ID, followed by the condition this subject was in (space separated).
For example:
```
s003 isolation
s004 isolation
s005 isolation
s006 isolation
s008 isolation
s101 control
s102 control
s103 control
s104 control
s105 control
```
You can create a file like this in `scripts/group_level/glm` and put its name as
the group_list variable in the tfce.par file.

Once you have these files set up, you can run the analysis with 
`bash run_tfce_FSL -p tfce_TSK.par`.
FSL handles the parallelization of this analysis on its own, so this will launch 
a ton of jobs (depending on how many permutations you specified in your tfce.par file).
Be careful if you're running multiple TFCE analyses at once, since you might hit
the maximum number of jobs you can have in the queue/running. Since it's so heavily
paralellized, the analysis will typically finish in 10-20 minutes. 
