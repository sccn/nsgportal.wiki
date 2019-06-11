Just like many other EEGLAB functions, users can interact with _pop_nsg_ through either the graphic user interface or using command line tools. The command line tools allow users to largely automate their analysis and make the process easy to reproduce.

# Using EEGLAB command line tools to NSG
Users must first install the plug-in. It may be downloaded from Github at https://github.com/sccn/nsgportal (select Download Zip on Github). To install the plug-in, simply uncompress it into your EEGLAB You can verify/plugin folder. Verifying the installation by typing *help pop_nsg* and running it in the MATLAB Command Window. *pop_nsg* help message should display in the window indicating a successful installation.

For any function of EEGLAB plugin to NSG, you can type "help *function_name*" to read its full documentation. The documentation is a great source explaining what the function does, examples of how to use it, what inputs  are allowed, and what outputs it produces. It should always be your go-to when you're unsure about how to use the function.

## Setting credentials - *pop_nsginfo*
Use function *pop_nsginfo* to specify your NSG credentials. The function accepts key-value pair inputs, allowing users to specify their NSG user name, user password, and path to folder where NSG data will be downloaded. NSG key and NSG url are acceptable keys but need not be changed. 
```
pop_nsginfo('nsgusername', 'your_username', 'nsgpassword', 'your_password', 'outputfolder', '/path/to/output/folder');
```
Running *pop_nsginfo* without any arguments will bring up its GUI interface.

## Interacting with NSG jobs - *pop_nsg*
The function *pop_nsg* allows you to create and run NSG job, test the job on your local computer, retrieve its result, and delete the job. An example of running a job on NSG using *pop_nsg*:
```
[currentjob, alljobs] = pop_nsg('run',path2zip,'filename', 'run_ica_nsg.m');
```
Running *pop_nsg* without any arguments will bring up the graphic interface.

To check on the status of a job running on NSG, use function *nsg_recurspoll*.

# Summary
This article introduced you to the command line tools of EEGLAB plug-in to NSG. To see detailed explanation and examples of how to use EEGLAB to NSG command line tool, check out [this tutorial](https://github.com/sccn/nsgportal/wiki/Creating-and-managing-an-NSG-job-using-pop_nsg-from-the-command-line)