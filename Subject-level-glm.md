Once preprocessing is done you can move on to analyses. First, you can run a 
first level (subject level) GLM. You'll find analysis scripts for this in 
`scripts/sub_level/glm`.

First, copy the parameter file in that directory `par_glm.m` to `par_glm_TSK.m`.
This is optional, but it helps keep things organized to create a different file
for each analysis. Open up the file and fill out all the parameter settings for
your analysis. Keep in mind that you need to use Matlab syntax in this file.
This parameter file is essentially a SPM12W parameter file, so you can look at
their [documentation](https://github.com/wagner-lab/spm12w/wiki) and
[tutorial data](https://github.com/wagner-lab/spm12w/tree/master/tutorial_data) 
for help as well. 

Once your parameters are filled out, you can run the analysis. You need to provide
the parameter file to `run_glm_SPM12W` and run it using 
`bash run_glm_SPM12W -p par_glm_TSK.m`

By default, this will run all new subjects. If you want to run all subjects and 
overwrite their files if they were already done, you can add `all` to the end of
the command. You can also provide specific subjects to run 
(see `bash run_glm_SPM12W -h` for more info).

This script launches one job per subject. Depending on your data and your model,
these should each take 10-20 minutes to run. The output will go in the analysis
directory according to SPM12W conventions `analysis/<user>/glm/glm_TSK/`