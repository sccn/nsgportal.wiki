# Using pop_nsg command line tools in your EEGLAB plugin

 The main goal of this tutorial is to demonstrate the use of *pop_nsg* command line tools (see [Tutorial 2](https://github.com/sccn/nsgportal/wiki/Creating-and-managing-an-NSG-job-using-pop_nsg-from-the-command-line)) to implement EEGLAB plugins equiped with NSG capabilities. This is demonstrated here through the implementation of a sample plugin with the use of *pop_nsg* command line tools. The plugin implemented for this purpose (*pop_nsginfo*)  is a light-weight version of *pop_runamica* implemented with the goal to compute ICA using a selected algorithm (from a list of three available options) on an EEG set loaded in EEGLAB. However, rather than showing the many options and parameters available in *pop_runica*, *pop_runicansg* focus is the integration of the *pop_nsg* command line tools for boosting computing performance. Each of the steps involved in this process will be discussed in detail in this tutorial.
  
  Before starting the tutorial, make sure to specify your NSG credentials using *pop_nsginfo* either through the EEGLAB menu item **Tools > Send to NSG portal > Change NSG portal settings and credentials** or by calling the function *pop_nsginfo* through the command line. Make also sure to have the *nsgportal* plugin folder under *../eeglab/plugins*.

   
## The sample plugin *pop_runicansg*
  
The plugin (*pop_runicansg*) implemented for this tutorial is distributed with the *nsgportal* plugin files and can be found in *nsgportal/demos/demo_plugin/runicansg/*. To install the plugin properly, move the folder containing the plugin (*runicansg*) to *../eeglab/plugins* and restart EEGLAB.

In the plugin folder you will find two  files, [eegplugin_runicansg.m](https://github.com/sccn/nsgportal/blob/master/demos/demo_plugin/runicansg/eegplugin_runicansg.m) and [pop_runicansg.m](https://github.com/sccn/nsgportal/blob/master/demos/demo_plugin/runicansg/pop_runicansg.m).
 The first function is responsible for managing the display of the plugin from the EEGLAB main window as well as to provide the current EEG set loaded in EEGLAB as an input to *pop_runicansg.m*. The explanation of the syntax used in this function can be found in [this EEGLAB wiki section](https://sccn.ucsd.edu/wiki/A07:_Contributing_to_EEGLAB#How_to_write_an_EEGLAB_extension)  
 
The second function, though, would be the focus of this tutorial since the main functionalities of the plugin are implemented here. The plugin as, it was mentioned in the previous section, will compute ICA using one of the three methods implemented: 'runica', 'binica' or 'jader'. If called from the EEGLAB main interface (see figure below) the plugin will retrieve the current EEG set in EEGLAB and will prompt a new interface asking for the ICA method to use

<center>
<img src="https://github.com/sccn/nsgportal/blob/master/docs/img/plugin_runicansg.jpg" alt="drawing" width="600"/>
</center>

The plugin can be also called from MATLAB Command Window and in this case, you may pass as input the EEG set you desire to compute ICA on. See sample code here to compute ICA using *'runica'* implementation:

`OUT_EEG = pop_runicansg(EEG,'icatype','runica')`

After calling and executing the plugin, the function *pop_runicansg* will create a folder with the data and scripts required by an NSG job. Then, the function proceeds to submit the job to NSG, and once it is finished, it will retrieve and return the EEG set with the ICA decomposition. This processing has been split into the following steps.

1.  Sorting out inputs
2.  Creating a temporal folder and saving the input data. 
3.  Managing m-file to be executed in NSG
4.  Submitting job to NSG
5.  Activating sequential polling from NSG
6.  Downloading results
7.  Deleting Job
8.  Loading results in EEGLAB and returning results

Each of these steps will be explained in detail in the following subsections. Indication of these sections is a direct reference to the ones in the function [*pop_runicansg.m*](https://github.com/sccn/nsgportal/blob/master/demos/demo_plugin/runicansg/pop_runicansg.m).  
 
### Section 1: Sorting out inputs 
```
if nargin < 1   
    help pop_runicansg;
    return;
end

allalgs   = { 'runica' 'binica' 'jader' }; 

if nargin < 2
    % GUI call
    cb_ica = 'close(gcbo);';        
    promptstr    = { { 'style' 'text'       'string' 'ICA algorithm to use (click to select)' } ...
                     { 'style' 'listbox'    'string' char(allalgs{:}) 'callback', cb_ica }};
    geometry = { [2 1.5]};  geomvert = 1.5;                        
    result       = inputgui( 'geometry', geometry, 'geomvert', geomvert, 'uilist', promptstr, ...
                             'helpcom', 'pophelp(''pop_runicansg'')', ...
                             'title', 'Run ICA decomposition in NSG -- pop_runicansg()');
    if ~isempty(result)
        options = { 'icatype' allalgs{result{1}}};
    else
        return;
    end
else
    % Command line call
    options = varargin;   
end
```

In this section of the code, the plugin deals with sorting out the inputs provided to the function *pop_runicansg.m*. Notice how the code is supporting the two ways of invoking the plugin, from the EEGLAB main GUI (see **GUI call** section on the code) and by a MATLAB command line call (See **Command line call** section on the code). Let's say the function is called with only one argument, the EEG set where ICA wants to be computed. This action will trigger a graphic user interface requesting the algorithm to be used to compute ICA. The selected option will be stored in the variable *options*. If on the other hand, the function is called by providing the ICA algorithm to use (by using the option '*icatype*') then the function will assign this value to the variable *options* automatically.

### Section 2: Creating a temporal folder and saving the input data 
In the first part of this section, the information of your NSG credentials and NSG options like the output folder to save the results are retrieved by invoking the script *nsg_info.m*. These options, of course,  has to be set before by using *pop_nsginfo.m* as it was explained before (see [here](https://github.com/sccn/nsgportal/wiki/Using-EEGLAB-plug-in-to-NSG#setting-credentials)). 
This information is used to create a temporal folder (*runicansgtmp* in our case) in the NSG output folder (defined with *pop_nsginfo.m*).
The option of the location of the temporal folder is up to the programmer. In our example, though,  it was deemed appropriate to use the same output folder defined in the NSG options since it is assumed the user will have permissions to write and modify files in this location (since the option is defined by the user).

```
nsg_info; % get information on where to create the temporal file
jobID = 'runicansg_tmpjob'; % Job ID

% Create a temporal folder
foldername = 'runicansgtmp'; % Temporal folder name
tmpJobPath = fullfile(outputfolder,'runicansgtmp');
if exist(tmpJobPath,'dir'), rmdir(tmpJobPath,'s'); end
mkdir(tmpJobPath); 
```

Then the input data is saved in the temporal folder. See code below.

```
% Save data in folder previously created. 
% Here you may change the file name to match the one in the script you will run in NSG
pop_saveset(EEG,'filename', EEG.filename, 'filepath',tmpJobPath);
```
Here the name of the data file was not changed but it may be modified to be consistent with its treatment in the next section.

### Section 3: Managing m-file to be executed in NSG
Here the script to be executed in NSG will be written in a programmatically way. The reason for this is to allow the inclusion in the script to be executed of options that are provided by the user and can not be foreseen beforehand. For example, in the plugin sample (see Section 3 in the code) we are providing the name of the dataset to use, and the ICA algorithm selected/defined by the user.

In our example, a generated sample script should look like the following:

```
eeglab;
EEG = pop_loadset('tempdatafile.set');
EEG = pop_runica(EEG, 'icatype','runica');
pop_saveset(EEG, 'filename', 'eeglab_dataset.set');
```
Here icatype = 'runica' and EEG file name is *eeglab_dataset.set*.

To generate this script, the following code is used in *pop_runicansg.m* (Under Section 3 in the code):

```
fid = fopen( fullfile(tmpJobPath,'runicansg_job.m'), 'w');
fprintf(fid, 'eeglab;\n');
fprintf(fid, 'EEG = pop_loadset(''%s'');\n', EEG.filename);
fprintf(fid, 'EEG = pop_runica(EEG, ''%s'',''%s'');\n', options{1},options{2});
fprintf(fid, 'pop_saveset(EEG, ''filename'', ''%s'');\n',EEG.filename);
fclose(fid);
```

The way used here of writing the script to be executed in NSG in a programmatically way may be avoided if the options are known beforehand, or for example, if we rename the data to match the name to be used in the script. 

### Section 4: Submitting job to NSG
In Section 2 and 3, the job files were created in the folder *runicansgtmp*. In this section, the job is submitted to NSG. This part of the code may looks similar the one used in the [Tutorial 2](https://github.com/sccn/nsgportal/wiki/Creating-and-managing-an-NSG-job-using-pop_nsg-from-the-command-line).

```
jobstruct = pop_nsg('run',tmpJobPath,'filename', 'runicansg_job.m', 'jobid', jobID,'runtime', 0.5); 
```
Observe here that although some NSG options are hard-coded in the plugin code, it may be possible for the programmer to allow the input of these options from the plugin function.

 Alternatively, the plugin function may end up in this section (Section4) and the user can be routed to track the job status from the *pop_nsg* GUI. Notice the jobs may take some time to stage in NSG and then to be processed, so in the case you don't want your computer waiting for the job to finish, we encourage the developer to follow this advice. If on the other hand, the programmer is willing to develop a plugin that will hang until the process is finished then the function must continue as in our example.

### Section 5: Activating sequential polling from NSG
In this part of the code, we trigger the execution of a sequential job status polling through *nsg_recurspoll.m* for the job recently submitted.
 
```
jobstructout = nsg_recurspoll(jobstruct,'pollinterval', 60);
```
Then, the function will retreive the job status every 60 seconds (see option *'pollinterval'*) and will stop its execution once the job is completed.

### Section 6: Downloading results
After exiting the function *nsg_recurspoll.m* the results of the submitted task are downloaded. 

```
pop_nsg('output',jobstructout); 
```

### Section 7: Deleting Job
Alternatively, the job can be removed from NSG. 

```
pop_nsg('delete',jobstructout);
```
Generally, while using this scheme with *pop_nsg* command line tools, it is recommendable as a good practice, to remove the job once the results are retrieved. This will avoid cluttering your NSG account with jobs not needed anymore.
For the sake of simplicity in our example, we used a hard-coded job ID. This may be OK if no other job is submitted from the plugin while there is one still being processed at NSG, and if the job is deleted (as in this section) after retrieving the results. However, if developers are planning to deal with multiple and/or simultaneous submissions, we encourage them to create and use a different scheme for generating job IDs, so issues while identifying jobs at NSG do not arise. 

### Section 8: Loading results in EEGLAB and returning results
Here the EEG set with the computed ICA decomposition are loaded and returned as output.
Here the path to the output folder defined in nsg_info.m is used.

```
OUT_EEG = pop_loadset(EEG.filename,fullfile(outputfolder,['nsgresults_' jobID],foldername));
```

## Example on executing pop_runicansg
 In this example, we will use the plugin *pop_runicansg* in a sample EEG dataset. A few observations will be made on the performance, messages, and files generated during the execution.

### Load data
 Here we will use the EEG sample data *eeglab_data_epochs_ica.set* distributed with EEGLAB and located in *../eeglab/sample_data/* . To load the data either use the GUI from the main EEGLAB GUI (**File > Load existing dataset**) or by using the command line call to pop_loadset (see example below).
 
 `EEG = pop_loadset('filename','eeglab_data_epochs_ica.set','filepath','/eeglab/sample_data/');`


### Call and execute pop_runicansg
We will now compute the ICA decomposition of the EEG data lodaded in the previous section by using *pop_runicansg* and selecting the 'runica' method. To execute this in the plugin either go to **Tools > Run ICA NSG** and select the ICA method 'runica' in the new GUI that will pop up. Press OK, after the selection.
 To execute the same procces but from the command line, use the following command:
 
 ```
 OUT_EEG = pop_runicansg(EEG,'icatype','runica');
 ```
 
### While waiting the results
After calling and executing *pop_runicansg*  you will see in the MATLAB Command Windows a somehow similar message to this one (it may variate across jobs submissions, but will preserve pretty much the format):

```
1  >> Scaling components to RMS microvolt
2  >> Saving dataset...
3  >> Job has been submitted!
4  >> Accessing jobs on NSG...Done.
5  >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-1 >> EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
6  >> Accessing jobs on NSG...Done.
7  >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
8  >> Job status on 6-10-2019 15:10:3 : QUEUE
9  >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
10 >> Job status on 6-10-2019 15:11:3 : SUBMITTED
11 >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
12 >> Job status on 6-10-2019 15:12:3 : LOAD_RESULTS
13 >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
14 >> Job status on 6-10-2019 15:13:3 : COMPLETED
15 >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
16 >> ./runicansgtmp/
17 >> ./runicansgtmp/eeglab_data_epochs_ica.set
18 >> ./runicansgtmp/tempdatafile.fdt
19 >> ./runicansgtmp/runicansg_job.m
20 >> ./runicansgtmp/tempdatafile.set
21 >> ./runicansgtmp/eeglab_data_epochs_ica.fdt
22 >> ./scheduler_stderr.txt
23 >> ./scheduler_stdout.txt
24 >> ./stderr.txt
25 >> ./stdout.txt
26 >> Done.
27 >> File downloaded and decompressed in the
28 >> output folder specified in the settings
29 >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
30 >> Accessing jobs on NSG...Done.
31 >> Accessing job: "https://nsgr.sdsc.edu:8443/cipresrest/v1/job/ramonmc/NGBW-JOB-EEGLAB_TG-291E9AF9FAB64B918C07259E310A3A78" on NSG...Done.
32 >> Accessing jobs on NSG...Done.
33 >> pop_loadset(): loading file /Users/amon-ra/Downloads/nsgtmp/nsgresults_runicansg_tmpjob/runicansgtmp/eeglab_data_epochs_ica.set ...
34 >> Reading float file '/Users/amon-ra/Downloads/nsgtmp/nsgresults_runicansg_tmpjob/runicansgtmp/eeglab_data_epochs_ica.fdt'...
35 >> Scaling components to RMS microvolt
```

The first and second lines are indicating that the dataset provided as an input was saved in the temporal folder *runicansgtmp*. The following two lines (line 3 and 4) are confirming that the job was submitted to NSG. Then the next lines from 5 to 14 are sequential updates on the status of the job. Lines 15 to 32 are related to the download of the results of the job. Then the rest of the lines (33-35) are just informing about the loading of the data for the output of the function.
Note this is the whole output print of a job, so to generate all these messages will require the execution to fully finish. Consider this may take some time.

 If you feel curiosity regarding the job generated from the call of  *pop_runicansg*, check the folder indicated for NSG downloads and go to a folder named '*runicansgtmp*'. This will contain the files and data submitted to NSG as a job.
 
##  Final notes
Here we showed through an example of how HPC resources can be integrated seamlessly in an EEGLAB plugin implementation by using *pop_nsg* command line tools.
This example though does not pretend to be a strict guide on how to implement a plugin with NSG capabilities but as proof of concept regarding that idea. In addition, the implementation scheme may be used as an alternative for the implementation of EEGLAB plugins with NSG capabilities.