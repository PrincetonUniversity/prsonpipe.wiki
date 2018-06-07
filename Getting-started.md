## Getting Started

### Do you have:
1. a PNI account?
2. a basic knowledge of Bash?
3. an SSH key set up for Git on the cluster?*
   - if you get an error like this, you likely do not have an SSH key set up: 
   "Permission denied (publickey)."

If you are working on Della, you also need:
4. A della account

If you don't have all of these, please refer to the "fMRI data" page on the lab wiki  
*Optional, but recommended

### 1. Configure your cluster accounts
You'll only have to do this part once for each cluster. 
On Spock:
1. SSH into spock (`ssh -Y <netID>@spock.pni.princeton.edu`)
2. Open up your `~/.bashrc` in a text editor (nano is easy to use)
3. Add the following line to the end of this file to load the lab's modules:
On Spock: `export MODULEPATH=/jukebox/tamir/modules:${MODULEPATH}`
4. Exit and log in again, or type `source ~/.bashrc` to apply the new settings

On Della:
1. SSH into della (`ssh -Y <netID>@della.princeton.edu`)
2. Get access to PNI's modules by typing: `/tigress/PNI/setup`
3. Open up your `~/.bash_profile` in a text editor
4. Add the lab's modules by adding the following line to the end of this file:
`export MODULEPATH=/tigress/TAMIR/modules:${MODULEPATH}`
5. Exit and log in again, or type `source ~/.bash_profile` to apply the new settings

Tip:
- You can set up an alias for each cluster on your computer, so you don't have
to type the whole ssh command every time. Make sure you are logged out of all 
clusters and open you own `~/.bash_profile`. Add lines like this to it: `alias spock_login="ssh -Y spock.pni.princeton.edu"`
Open a new terminal window or `source ~/.bash_profile` to activate. Now, you can
log in to the cluster just by typing `spock_login`

### 2. Creating your study directory
1. Log on to Spock or Della
2. Navigate to your scratch directory. On Spock: `/scratch/<netid>`, on Della: `/scratch/gpfs/<netid>`
3. Inside your own scratch directory, clone the pipeline into a new directory. 
This will be your study directory. It's easiest to give it the same name as the 
jukebox directory that has your raw data in it:
```bash
git clone git@github.com:PrincetonUniversity/prsonpipe.git '<study_dir>'
```

If you don't have an ssh key set up for github, you can use https instead of ssh.
Just put `https://github.com/PrincetonUniversity/prsonpipe.git`, instead of
`git@github.com:PrincetonUniversity/prsonpipe.git` in the git clone command.

You now have an empty study directory set up. Feel free to `cd` in and look
around.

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

You can now [[set up your study|Setting-up-your-project]]