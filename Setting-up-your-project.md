## Setting up your project

Once you have your study directory set up, you need to add your study's parameters.
You'll start with general study parameters in `auxil/study_info.par`

#### study_info.par

##### 1. Project settings

For each variable in this file, change them to match your study. 

- `PROJECT_DIR` is the full path to your study directory (in `/scratch/<netid>' on 
spock, or in `/scratch/gpfs/<netid>` on della).
- `BACKUP_DIR` is the directory on a backed up volume like `/jukebox` on spock or
`/tigress` on della that contains raw data, and everything you never ever want to lose.
- `TASKS` are 3 uppercase letter codes that denote different tasks you ran in this
project. Note that resting state is also counted as a task (I use `RST` as the 
task name for it)
- `PKG_DIR` and `MATLAB_PKG_DIR` should point to the lab volume on the cluster you 
are using. On spock, this should be `/jukebox/tamir` and on della it's `/tigress/TAMIR`.
On each cluster, these directories have a pkg subdirectory with packages the DAMN
pipeline depends on.

##### 2. Run order

After completing all the variables, you'll see two commented out blocks saying:
"DON'T TOUCH THIS". To be clear, you shouldn't touch those commented out blocks.
Instead, you'll just edit the part below the comment that says "ENTER RUN ORDER".
Here, you'll enter the order in which you typically collected your scans. You can
edit the order for specific subjects later. In the run order, your scans should 
adhere to these naming conventions so the pipeline can recognize them:

- `ERROR_RUN` is used for each run you do not want to import 
(like your localizer, or a scan that was aborted midway through). 
The localizer actually comes out as three runs, so add ERROR_RUN three times for that one.
- Your anatomical will simply be named `anat`
- Your epi's should be named `epi_<taskname>_r<runnumber>` (e.g. epi_TSK_r01). 
Note that the run number should always be 2 digits.
- Spin echo's are named in the format `<taskname>_SE_<direction>` (e.g. TSK_SE_AP and TSK_SE_PA). 
  * For spin echo's applicable to multiple tasks use `ALL_SE_AP` and `ALL_SE_PA`. 
  A task specific SE takes precedence over a general one.
  
For epi's, you should add the number of TRs after the name, separated by a space.
This is optional, but recommended, since it helps make sure the correct scan is converted.

Example:

ERROR_RUN  
ERROR_RUN  
ERROR_RUN  
epi_ABC_r01 130  
epi_TSK_r01 260  
epi_TSK_r02 260  
epi_XYZ_r01 109  
epi_XYZ_r02 109  
epi_XYZ_r03 109  
ALL_SE_AP 3  
ALL_SE_PA 3  
ABC_SE_AP 3  
ABC_SE_PA 3  
anat  

##### 3. Study description
After putting in your run order, you'll see a study description section.
In this commented out section, you should briefly describe you methods and procedure, 
for future reference or other researchers who may look at your pipeline at some point. 

#### prep.par
Now that you have filled out `study_info.par`, you can move over to the scripts directory.
Inside the preprocess subdirectory, you'll find a file called `prep.par`
Change the variables in this file to determine your preprocessing pipeline.
For each available step, you can choose a software package or turn it off.
All software package names should be in all caps (e.g. SPM12W, not SPM12w).

If you have multiple task with different preprocessing pipelines, you can edit them
for each task specifically later. Basically, this general `prep.par` file will be
copied for each task and then you can edit the parameters more. If your tasks are
completely different, you can leave `prep.par` unchanged and edit each task's file
later. I like to fill out the commonalities between the tasks in this `prep.par`
file at the start, so I only have to edit the variables that are different between the tasks.

### Initialize your project

Once you have filled out study_info.par, you can initialize your project. It's
helpful to complete prep.par before doing this as well, but it's not required.
Initializing your project will create global variables for you in `globals.par`
(these are used by pretty much every single script), set up subdirectories in 
raw and prep for each task's data, and some other helpful things. 
Just `cd` into the `scripts` directory, and type `bash init_project`