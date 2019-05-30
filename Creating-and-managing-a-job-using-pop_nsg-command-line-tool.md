Just like many other EEGLAB functions, users can interact with pop_nsg through both the graphical and command-line interface. Command-line tools allow users to largely automate their analysis and make the process more reproducible. Here we describe the process of submitting and managing a job using the command-line tools available from pop_nsg. 

We will use the same job created in section [Preparing your files to submit a job](https://github.com/nucleuscub/pop_nsg_wiki/wiki/Preparing-your-files-to-submit-a-job) and used in the [Demo 1](https://github.com/nucleuscub/pop_nsg_wiki/wiki/Demo-1:-Creating-and-managing-a-job-form-pop_nsg-GUI). You can download the tutorial script [here](https://github.com/dungscout96/nsgportal/blob/master/demo_command_line_tools.m) to follow along.

## Setting up NSG credentials
Before writing pop_nsg scripts, make sure you set your NSG credentials using the GUI. You can access the GUI through EEGLAB's menu item **Tools > Send to NSG portal > Change NSG portal settings and credentials** or by calling the function pop_nsginfo. Simply enter your NSG user name and user password (see description above on this page). Inputs **NSG key** and **NSG Url** do not need to be modified. The entry **Output folder** is the folder where NSG data will be downloaded.

<center>
<img src="https://github.com/nucleuscub/pop_nsg_wiki/blob/master/docs/img/500px-Nsgcredentials.png" alt="drawing" width="500"/>
</center>

## Overview of _pop_nsg_ command
The **pop_nsg** command can take zero argument. In which case, it will bring up the GUI interface (see [Demo 1](https://github.com/nucleuscub/pop_nsg_wiki/wiki/Demo-1:-Creating-and-managing-a-job-form-pop_nsg-GUI)). Otherwise, the first argument specifies the action you want to take with NSG. It can be:
* 'test': Perform test on the .zip or folder on your local computer
* 'output': Retrieve the output files of the job identifier or job structure
* 'delete': Delete job  associated to job identifier or job structure
* 'run': Submit .zip or folder provided as argument to run on NSG

Depending on the action, second argument will be either path to .zip or folder, or the job id or job structure. Optional arguments can be specified for 'run' action.

## Running a job
Start by specifying the path to your job's zip file or folder:
```Matlab
path2zip = '/Users/amon-ra/program_files/eeglab/plugins/nsgportal/demos/demo_jobs/TestingEEGLABNSG.zip';
```
To run the job using default options, type:
```MATLAB
[currentjob1, alljobs, com] = pop_nsg('run',path2zip); 
```
Default options will assign a randomly generated id to the job and submit the job to run on NSG using default job parameters. You can also specify values for the parameters by providing Key-Value pair arguments to the function call. Optional arguments include:
* 'jobid'     :   String with the client job id. Default: None
* 'outfile'   :   String with the name of the results file. Default: ['nsgresults_' jobname] . Jobname here is the                         name of the file submitted. 
* 'runtime'   :   Time (in hours) to allocate for running the job in NSG. Default: 0.5
* 'filename'  :   Name of main file to run in NSG. Default: 'test.m'
* 'subdirname':   Name of Sub-directory containing the main file i.e. if your main file is not on the top level directory. Default: None

Example of a run job command with optional arguments specified:
```
[currentjob1, alljobs, com] = pop_nsg('run',path2zip, 'jobid', 'runica_testing','runtime', 0.3,'filename', 'run_ica_nsg.m' ); 
```

The function returns the job object of the  recently submitted job (currentjob1), a structure containing information of all jobs in NSG under your credentials (alljobs), and history of EEG's command (com).

## Checking status of the job sequentially
After the job is submitted it will be processed by NSG server. You can check the status of the job periodically by calling the function _nsg_recurspoll_, providing the jobid and the polling interval (optional):
```
jobstruct = nsg_recurspoll('runica_testing','pollinterval', 30);
```

Please note that the polling interval should be specified in seconds and should be higher that 450 seconds. Please keep polling frequency as low as possible to avoid overloading NSG.

The function returns a structure containing status of the job pertaining to the jobid. Once you verify that the job has been completed, you can retrieve its results using pop_nsg.

## Retrieving results from a job
Job's results can only be retrieved once the job has been completed. Check the job's status with **nsg_recurspoll** to confirm that the job has finished before accessing its result. Otherwise, the function call will error out.

Accessing the job results simply by providing the job object:
```
[currentjob2, alljobs, com] = pop_nsg('output',currentjob1); 
```
_currentjob1_ contains the object of the job we want to retrieve results from. _currentjob2_ contains the result of that job. _alljobs_ and _com_ are also returned, containing information for all NSG jobs under the user's credentials and history of EEGLAB's command.

## Deleting a job
Syntax for deleting a job is similar to retrieving job results. Simply provides the job object as the second argument:
```
[jobdeleted, alljobs, com] = pop_nsg('delete',currentjob1); 
```






