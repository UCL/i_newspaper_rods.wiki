Data is on iRODS at the moment, although new data might need to be stored in the new GPFS.

To access the data on iRODS via command line, we need to install and configure `icommands`. Legion and Grace already have a module called "icommands" that can be used to access the data. More information here:


It's also possible to browse the data using a file browser. For example, on Mac it's possible to use Finder:

1. From Finder's menu, click on `Go` -> `Connect to server`. 
1. Enter `https://webdav.rd.ucl.ac.uk:4443` and click on `connect`. 
1. It will bring up a folder called `rd009s`, the project code on Research Data Storage. It has several folders with the BL and TDA datasets. They are a bit untidy. All the XMLs can be accessed on:
    * 1985 - 2009: `TDA_GDA_1785-2009`
    * 2010: `TDA2010`

    The scans are in `tif` format, and can be accessed in these folders which also contain the xmls:
    * 1985 - 2009: `2TB-Drive-Transfer-06-07-q2016/TDA_GDA_1785-2009`
    * 2010: `2TB-drive/TDA_2010`

