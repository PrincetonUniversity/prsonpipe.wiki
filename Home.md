# Overview

This pipeline is meant to help run your analyses smoothly on the clusters, even 
if you need to use various different software packages. The DAMN pipeline currently
includes scripts for preprocessing, first level glm, and second level glm.

## Available options and packages
There are tools from [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki), 
[SPM12w](https://github.com/wagner-lab/spm12w), 
and [SPM12](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/)'s DARTEL toolbox available.

For preprocessing, the pipeline currently offers the following options:

- Slice timing
  * SPM12W
- Motion correction
  * SPM12W
  * DARTEL*
- Unwarping
  * SPM12W (unwarping without a field map)
  * TOPUP + DARTEL* (opposing direction spin echos as field map)
  * DARTEL* (no field map) 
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

*Note: DARTEL here really means SPM12 and its fieldmap toolbox. These are included 
in the same script as the DARTEL normalization + smoothing. To avoid confusion with
SPM12W, the name DARTEL is used throughout to refer to these SPM12 functions.

There are first level (subject level) glm scripts available based on SPM12W, 
ROI analysis scripts based on FSL, and second level (group level) glm scripts based
on SPM12W and FSL's randomise.


## Structure
The basic file structure is based on [SPM12w](https://github.com/wagner-lab/spm12w), 
and looks like this:
```
|-- analysis (for analyzed data)
|-- auxil (for study parameters, onset times, roi masks, etc.)
    |-- archive (for subject list, raw data, run orders) 
|-- output (for slurm job logs)
|-- prep (for preprocessed data)
|-- qa (for quality assurance output)
|-- raw (for raw data, in gzipped nifti format)
|-- scripts (contains all scripts)
```

# Pipeline basics & terminology
## Basic structure
Scripts for each step (importing data, preprocessing, analysis) are split up into
a run_ script that calls one or multiple sbatch_ scripts. These rely on a parameter
file, which is either a bash script with the .par extension, a matlab script that starts
with par_ and ends in .m, or a json file that starts with par_ and ends in .json.
Generally, you make sure the parameter file has the parameters to do what you want,
then you run the run_ file. This will launch one or more jobs on the cluster. You
can check what's running by typing `squeue -u $USER` and you can check what recently
finished (or failed) with `sacct`. If a job fails, the cluster should automatically
send you an email as well.

## Logging
You can look at the logs from all jobs in the `output/` directory. These logs will
always end in the job ID number, followed by .out. You can therefore easily access
them if you have the jobID: `output/*<jobID>.out`. If you don't have the job ID,
you can find them based on the job name (e.g. FSL_topup). Subject specific jobs
usually contain the subject ID in the name as well.

Each script will typically also maintain one or more log files in its output directory. 
These always start with LOG.

## Tasks
Data (and processing) is organized by tasks (i.e. data collected during a specific task, or resting state).
Within the pipeline, task names consist of 3 all caps letters. For example, if you
collected data on a sharing task and a resting state scan, you would have two tasks.
To easily remember which one is which you can name them SHA and RST. These names
will then be used to keep the data from these two tasks separate from one another.
*In the documentation, the task name TSK is often used as an example.*

## Subjects
Each subject should be named with a 3 digit number. Within the pipeline, a subjectID
looks like this: s000, where the zeros are replaced with the subject number.

## Naming subjects on the scanner during data collection
When you collect data on the scanner, you should already have the subject number
in the filename. It's important that the subject name you put into the scanner ends
in _\<subject number\>. The naming convention typically used is 
`<yy><mm><dd>_<lab_name>_<study_name>_<subject_number>`, e.g. `161104_tamir_socdep_045`.
If you have a study with multiple conditions, you can reflect condition assignment
in the subject number. Since most studies won't have subjects in the triple digits, 
you can use the first digit to denote condition. 
For example, all numbers under 100 are experimental condition and
all numbers over 100 are in the control condition. 


06/21/2018 JNM
