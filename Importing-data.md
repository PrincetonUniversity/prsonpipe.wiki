## Importing data

Importing your data will get the raw data in dicom format (as it comes off the scanner)
that's stored on the lab volume and convert it to .nii format with 
[BIDS](http://bids.neuroimaging.io/) compliant naming. 
These BIDS niftis are then renamed to the pipeline's naming conventions 
and copied into the `raw` directory.

First, `cd` to the `scripts/import_data` directory. For this step, it's vital that
the parameters in the `par_import.json` file are all correct. These were copied
from your `study_info.par` file by `init_project` in the [[previous step|Setting-up-your-project]]
Make sure all the scans you collected are in there, 
and the protocol names match the names on your scanner protocol. 
This file also needs to be valid json. You can run 
`python -mjson.tool par_import.json` to check if it's valid json. 
This will print the contents of the file if it's all good, and show you an error
message if it's not. 

When you are certain the parameters are correct, you can import data from all subjects
using `bash run_import_from_labvol`. You can also import specific subjects by adding them as
arguments: `bash run_import_from_labvol s003 s004`. 
See `bash run_import_from_labvol -h` for more options.

`run_import_from_labvol` loops through each subject and runs `sbatch_dcm_to_bids` 
followed by `sbatch_bids_to_damn` in separate slurm jobs for each subject, as needed. 
The whole thing usually takes about 15 minutes per subject and, depending on queues
on the cluster, a lot of subjects will run at the same time.

At the end of the script's output on the command line, you will see a line like this:
`Submitted batch job 11111111`

That job waits for all the import jobs to finish successfully and writes DONE to the 
log file. This job number is useful information if you want to get started on the 
preprocessing without waiting for importing to finish. You can pass in the job number
given here as a dependency to the script you run for preprocessing using the flag
`-d <jobID>`. This will cause the preprocessing jobs to wait for the import jobs
to finish successfully. If one of the import jobs crashes, the preprocessing jobs
will be cancelled. 

Find instructions for the next step, [[preprocessing, here|Preprocessing]]