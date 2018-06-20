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

##### 2. Raw data parameters

After completing all the variables, you'll see two commented out blocks saying:
"DON'T TOUCH THIS". To be clear, you shouldn't touch those commented out blocks.
Instead, you'll just edit the part below the <<START_RO>> block.

This portion of `study_info.par` is a list of all the scans you collected. 
For each scan, it has several parameters for you to fill out that allow the pipeline
to find and recognize each of your scans in the dicom format that comes off the scanner.

The parameters should be provided as nested json objects (comments will be stripped).
The pipeline currently supports epis, anatomicals, and spin echos. These parameters
will be used to find the corresponding raw dicoms based on the header data provided
by the scanner. It also drops incomplete scans, and makes sure all the expected
data is in place. It's therefore important to fill this part out accurately.

The json structure allows you to put in multiple sets of parameters. The first is 
named "default". If you ran subjects with different parameters (e.g. you skipped
or aborted a scan), you can make another key after the closing brace of "default".
You can name this key according to the subjects it applies to. When these subjects'
data are converted, the script will only read in the parameters specified under 
that key. You can specify as many sets of parameters as you need.

__How to put in parameters__:
Put in parameters for each of your scans in the object under the "default" key
(and/or a custom key if you need it).

_For epis:_
- use the 3 letter task name as the key (e.g. "TSK" or "RST")
- provide the following parameters:
  * type : type of scan. Should always be "task" for an epi (even if it's resting state)
  * protocol_name : (partial) protocol name used on the scanner. This will be used to
                    find which dicoms belong to this task. It will check all the names
                    in your scanner protocol and see if they contain the string provided.
                    It's ok to just put part of the name, just ake sure to provide 
                    enough of the protocol name to make it unique to this task.
  * nruns : number of runs (i.e. number of scans for this task)
  * ntrs : number of TRs per run (i.e. number of volumes)
  * useMoCo : do you want to use the scanner's online motion corrected scans, if available?
- make sure you have a closing } and a , after your parameters
- add each task with a separate key

_For spin echos:_
- use "TSK_SE" or "ALL_SE" as the key. Replace TSK with the task that these spin
echos go with (e.g. "RST_SE"). If you use keyword ALL_SE, the spin echos will be used
for every task that doesn't have specific spin echos. This way, you can specify
multiple spin echos if you have different tasks with different scanner protocols.
- provide the following parameters:
  * type : Should always be "fieldmap" for spin echos
  * protocol_name : Should be an object with two keys: "AP" and "PA". These should
  have different (partial) protocol names.
  * useMoCo: use scanner's motion corrected version, if available?
- make sure you have a closing }, after your parameters
  
_For anatomical:_
- use "anat" as the key. 
- provide the following parameters:
  * type : Should always be "anat"
  * protocol_name : (part of) the protocol name used on the scanner. Make sure it's
  unique to the anatomical
  * useMoCo : use scanner's motion corrected version, if available?
  * modality : type of anatomical scan (e.g. "T1w", "PD") 
  [See BIDS spec (pg. 20)](http://bids.neuroimaging.io/bids_spec.pdf) for available options.
- make sure you have a closing }, after your parameters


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

Initializing your project will use the information provided in `study_info.par`
to create global variables for you in `globals.par`
(these are used by pretty much every single script), copy your raw data parameters
to `scripts/import_data/par_import.json` and make sure you provided valid json,
set up subdirectories in raw and prep for each task's data, and some other helpful things. 

To initialize you project, `cd` into the `scripts` directory, and type `bash init_project`

If you get a warning about invalid json, you should fix it inside the generated
`scripts/import_data/par_import.json` file, as instructed by the warning message. 

After initializing you project, `study_info.par`
is no longer used. Instead, the information you provided is read from the files created
by `init_project` (e.g. `globals.par`). If you made a mistake in `study_info.par`,
you can re-initialize your project with the corrected `study_info.par` by running
`bash init_project overwrite`

You can now move on to the next step: [[importing your data|Importing-data]]