## Available options
We use multiple software packages for preprocessing. This includes:
 - [SPM12W](https://github.com/wagner-lab/spm12w): a wrapper around SPM12 developed 
 by Dylan Wagner and colleagues
 - DARTEL: SPM12 scripts optimized for paralellization on the cluster, which use
 the DARTEL toolbox for coregistration (to avoid confusion with SPM12W, we refer to
 all the accompanying SPM12 code as DARTEL as well)
 - FSL: most FSL preprocessing scripts included here are out of date, since one of the SPM's is
 the more popular choice. However, we do still use FSL for bandpass filtering, and
 include FSL's Topup tool for spin echo field maps.
 
 Generally, it's recommended to switch between different softwares as little as 
 possible, since that will get you the most optimized performance. You should only
 combine different packages if you have good reason to do so.
 
Currently, the pipeline has the following options for preprocessing your data:

- Slice timing
  * SPM12W
- Motion correction
  * SPM12W
  * DARTEL
- Unwarping
  * SPM12W (unwarping without a field map)
  * TOPUP + DARTEL (opposing direction spin echos as field map)
  * DARTEL (no field map) 
- Normalization
  * SPM12W (regular spm12 normalization)
  * DARTEL (generates study specific template, normalizes to that, 
  then to MNI space. Can run with standard template as well if you don't have 
  enough subjects yet for a common template or just want to save time)
- Smoothing 
  * SPM12W 
  * DARTEL (requires normalization in Dartel as well)
- High pass filtering
  * FSL
  
## How to preprocess your data
All scripts you need for preprocessing are in the `scripts/preprocess` directory.
Here, you will find parameter files (ending in `.par`), the script you'll run to
take care of preprocessing for you `run_prep` and all the scripts and files it
relies on (`sbatch_prep_` scripts that are submitted to the cluster's scheduler,
 `matlab_prep` matlab scripts, and `pfile_` templates to help automatically 
 generate parameter files for the `sbatch_prep_` scripts).
 
 First, make sure your parameter files are filled out correctly. If you only collected
 data on one task, or you indicated in `study_info.par` that all tasks use the same
 preprocessing pipeline (`PREP_SEP=0`), then you'll only have a file called `prep.par`. 
 If you have multiple different tasks with different preprocessing pipelines, 
 you'll also have a `prep_TSK.par` file for each task (these were created by 
 the `init_project` script). Fill out variables for each step. Note that the unwarp
 and normalization sections have extra parameters, depending on the software you choose. 
 If you are not using the software labeled in the comments above these variables, 
 they won't be used so you don't have to change them. If you are using the labeled
 software, the defaults are ok in most cases but you should check closely to make sure.
 
 When you are happy with your `prep.par` file(s), you can run your preprocessing.
 By default, `run_prep` runs all tasks one by one. If that's what you want, you
 can just type `bash run_prep` and let it do it's thing. If you only want to run
 preprocessing for a single task, you can pass the task name (three all caps letters)
 to `run_prep` like so: `bash run_prep -t TSK`. There are a few more options available
 to control the behavior of `run_prep`. Type `bash run_prep -h` to see all options.
 
When you run `run_prep`, it'll find out which consecutive steps are set to the same
software package. It'll then create a parameter file for this software packages, 
based on the settings you provided in the `prep.par` or `prep_TSK.par` file. These 
parameter files are named `p_<software>_<TSK><step prefixes>_<yymmdd-time>.m`. Each
p file is passed to the corresponding `sbatch_prep_<software>` script in an sbatch
job. Depending on the softwares you selected, you will either have separate jobs
for each subject, so they run in parallel, or you will have one job 
(if you're using DARTEL) that runs all subjects together and takes care of 
parallelization and optimization within the script. 

You can check on the submitted preprocessing jobs using `squeue -u $USER` for 
currently queued or running jobs, or `sacct` for recently completed jobs. 
The jobs will log their progress in the `output` directory. 
If a job fails, you can look at the record here to see what happened. 
The file will be marked with the job's ID number, so you should be able
to view it easily by typing `less output/*<jobID>.out`, where \<jobID\> is the ID number.
 
 Once the preprocessing jobs finish, you can find your output in `prep/TSK/<prep code>`.
 The \<prep code\> here stands for a string that describes the basic preprocessing 
 pipeline. It has lowercase letters that correspond mostly to the prefixes SPM uses
 for preprocessing steps, followed by uppercase letters that denote the software
 that step ran in (<b>D</b>artel, <b>S</b>PM12W, <b>F</b>SL, or <b>N</b>one). 
 The preprocessing steps are: a = slice timing, r = motion correction
 (realignment), u = unwarp, w = normalization, s = smoothing, f = bandpass filter.
 This organization allows you to run different preprocessing pipelines on the same 
 raw data without losing track of which one is which. 
 
 This directory will contain subdirectories for each subject, as well as log files
 (starting with LOG) and a copy of the par file you used to submit the preprocessing jobs
 so you can quickly look up what happened during preprocessing later on. 
 For steps run individually for each subject, there will be another LOG file in 
 the subject's subdirectory.
 
 If the preprocessing finished without errors, the files starting with `epi_` in 
 each subject's `prep/TSK/<prep code>` subdirectory are the fully preprocessed epis. 
 The files with prefixes are intermediate files that you can take a look at if 
 the preprocessed data looks off and you're trying to see where it went wrong.
 For analyses, you should just use the `epi_` files without any prefixes.
 
 