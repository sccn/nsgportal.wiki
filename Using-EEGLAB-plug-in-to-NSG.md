The plug-in may be downloaded from Github at https://github.com/sccn/nsgportal (select Download Zip on Github). To install the plug-in, simply uncompress in your EEGLAB /plugin folder. The plug-in should then appear in the EEGLAB Tools submenu.

<center>
<img src="https://github.com/nucleuscub/pop_nsg_wiki/blob/master/docs/img/500px-Nsgmenu.png" alt="drawing" width="500"/>
</center>


## Setting credentials
The first step is to specify your NSG credentials. Use menu item **Tools > Send to NSG portal > NSG portal settings and credentials**. Simply enter your NSG user name and user password (see description above on this page). Inputs **NSG key** and **NSG Url** do not need to be modified. The entry **Output folder** is the folder where NSG data will be downloaded.

<center>
<img src="https://github.com/nucleuscub/pop_nsg_wiki/blob/master/docs/img/500px-Nsgcredentials.png" alt="drawing" width="500"/>
</center>

## NSG-EEGLAB graphical user interface: pop_nsg
The second step is to submit a job. Use menu item **Tools > Send to NSG portal > Execute EEGLAB script on NSG portal**.

<center>
<img src="https://github.com/nucleuscub/pop_nsg_wiki/blob/master/docs/img/pop_nsggui.jpg" alt="drawing" width="500"/>
</center>

Simply download this compressed archive (the same as in the section above on using the NSG web interface). Select the **Browse ZIP** button and select the ZIP file containing the eeglab script, the data it will call, and any Matlab functions it calls that are not in the EEGLAB distribution maintained on NSG. Then press the **Run job** button. More details on how to use the plug-in are available in [this video](https://www.youtube.com/watch?v=LnGD-vMBLqw).