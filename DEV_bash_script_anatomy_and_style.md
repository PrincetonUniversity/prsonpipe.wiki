If you are changing or adding scripts, you might find the guidelines
below helpful. Almost all bash scripts in the pipeline follow these
guidelines.
## General style
- scripts that call sbatch should start with `run_`, scripts that are called by
sbatch should start with `sbatch_`, matlab scripts with `matlab_`, and python scripts
with `python_`
- scripts using a specific analysis software (e.g FSL, SPM12W) should end in the 
software name in all caps, e.g. `_FSL` or `_DARTEL`
- max line length is 80 characters (soft). 90 is the hard limit, but 80 is highly 
recommended
- when breaking up a long function call, indent the next line
- indent with spaces, not tabs
- use comments throughout script, preferably max 1 line each 
- use double quotes and curly braces when calling variables
- don't use resource flags in sbatch calls inside scripts unless absolutely necessary.
Use the header inside the called script for resource allocation.
- label all output with a label based on the script name of the form `[SCRIPT]`.
This makes debugging easier
- start error messages with `${label} ERROR`
- end the script with `echo "${label} DONE"`. This allows other scripts to check if this
one finished successfully or not.
- use bash's trap function when working with temporary files to make sure temp files
are cleaned up no matter what.

## Flags
All flags are prefaced with a single dash, except the help flag. We have a few
standard ones that should only be used for the following:
- `-h`: help. `--help` or `-help` are processed the same as `-h`
- `-d`: dependencies. Jobs to wait for before running the jobs in this script
- `-l`: logfile. Path to the log file for this script, if different from default location

## Script Template
Here's a template of how each script is organized.

    #!/usr/bin/env bash
	# script name
	# 
	# date created: author
	# dates of major changes: author
	#
	# description of what script does
	#
	# guiding line for 1-line character limits:
	################################## 80 characters ###############################--- 90 ---
	# Packages used: 
	#    list of all packages used in this script
	#
	# Files sourced:
	#    list of all files sourced in this script, often globals.par and funcs
	#
	# Flags:
	#    list of flags used in this script, with their arguments. [] means optional(see wiki)
	#    -flag 		: description of flag
	#    [-flag] 		: description of optional flag
	#
	# Arguments:
	#    list of all non-flag arguments accepted by this script ([] means optional)
	#    arg		: description
	#
	################################################################################----------
	# 
	# sbatch variables (if applicable):
	# SBATCH -J script_name-%j

	# stop immediately when an error occurs
	set -e 
    echo "on host: $(hostname) "
        
    function help_func () {
    cat << END
      convert_check [-lh]
      Description:
      ------------
        <<write description (from header) here>>
      Usage:
      ------
        [-h | --help | -help]
          Display this help
        [-l <filename>]
          Override the default log file location with a different filename (full path).
          Default: ${PROJECT_DIR}/auxil/archive/LOG_convert.txt
        [-d <job ID>]
          sbatch dependency for convert_data jobs
    END
    }
    # First, check for help flag (multi-character flags not supported by getopts)
    if [[ $@ =~ --help|-help ]]; then help_func; exit; fi
    
    ######################### SET UP & PARSE ARGUMENTS #############################
    #Get the name of the directory this script is in, to create full path to globals.par
    #script_dir="$( cd "$(dirname "$0")" ; pwd -P )"
    script_dir="$(dirname -- "$(pwd)")"
    #Assuming the scripts dir is somewhere in the full path, this finds globals.par
    source "${script_dir%scripts/*}/scripts/globals.par"
    #Load/source other files here
    SUBID_LIST=${PROJECT_DIR}/auxil/archive/subid_list.txt
    
    #logfile variables (flag can overwrite filename initialized here)
    label="[SCRIPT]"
    logfile=${PROJECT_DIR}/<<path/to/LOG.txt>>
    
    #Parse flags other than help
    while getopts ":l:d:h" opt; do
      case $opt in
        l)
          logfile=$OPTARG
          if [ ! -d $(dirname $logfile) ]; then
            echo "$label ERROR: $logfile directory does not exist."
            exit 1
          fi
          touch $logfile
          echo "$label Using logfile: $logfile instead of default" | tee -a $logfile
          ;;
        d)
          init_dependency=$OPTARG
          #check if this is a number
          digit_re='^[0-9]+$'
          if ! [[ $init_dependency =~ $digit_re ]]; then
            echo "$label dependency job number $init_dependency is not a number."
            exit 1
          fi
          echo "$label Using initial dependency $init_dependency" | tee -a $logfile
          ;;
        h)
          help_func
          exit
          ;;
        \?)
          echo "$label ERROR: unknown flag specified: ${opt}. Use --help for help."
          exit 1
          ;;
        : ) #Catch options without arguments
          echo "$label ERROR: $OPTARG requires an argument. Use --help for help."
          exit 1
        esac
    done
    #remove used input args
    shift $((OPTIND -1))
    #check if there are remaining arguments, that have not yet been processed
    if [[ ! -z $@ ]]; then
      echo "$label ERROR: unused argument(s) ${@}. Use --help for help"
      exit 1
    fi
     
	# get subject IDs
        # call the function get_subs from funcs
	get_subs ${input_dir} ${output_dir} "${inputted_subs[@]}" 
	run_subs=( "${SUBS[@]}") # subjects to run through script

    ############################## MAIN BODY OF SCRIPT ################################
	echo "${label} $(date) beginning analysis" | tee -a ${logfile}


	# Write Done. to show end of script
	echo "${label} Done. $(date)" | tee -a ${logfile}

### Header

The header of each script contains:
- `#!/usr/bin/env bash` using simply `#!/bin/bash` is
not recommended because it leads to errors occasionally.
- the name of the script
- the creation date and author, e.g. `June 06, 2018: Judith Mildner (jmildner@princeton.edu)`
- date and author of any major edits after creation (with short description of edits)
- description of what the script does

Then, we add a delimiter line of 80 #s, followed by 10 -s to mark the max line length.

After this delimiter line, the header should list:
- packages used
- files sourced
- input flags accepted
- input arguments accepted 

### First section of body

In this section, some important housekeeping is done. 
- set the script to fail on non-zero exit codes `set -e`
- print the node the script is running on for easier debugging `echo "on host: $(hostname)"`
- create a help function that prints the script description, and all of the accepted
flags and arguments and their descriptions
- run the help function and exit if the script is run with a help flag
- delimiter line
- set output label, logfile, source files, parse flags and arguments, basically
do all the setup you need here
- delimiter line

After this, do whatever you need and end it with `echo "${label} DONE` (you can
put more in this echo statement, like date and time, but it has to start this way)