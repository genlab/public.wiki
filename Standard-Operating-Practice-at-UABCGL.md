To allow your work to be used efficiently, you have to follow a strict directory layout for your work. Follow these instructions carefully.

# Choose a name for your project
It's better if you can find a suitable single word name for your project. Otherwise, you can use a multi-word name, but make sure that you have no space in the name. Replace all the spaces with "underscore (_)". For example if you decide to have the name ```"my awesome project"```, then the final name will be ```"my_awesome_project"```.

# Directory layout
Create 4 directories under your project directory:

1. ```bin```: This contains your software that you will write. This will be a softlink to the a directory connecting to Github. This directory should definitely under Github control. Whenever you write a script name it sequentially by number, like this: ```01-parse_pfam_files.R```. The next script could be ```02-created_domain_map.R```, and so on.
2. ```data```: This is the data that you have downloaded. Try to avoid the temptation of renaming any files. Optionally, this directory should contain a ```Manifest``` file, that should list the filename, the URL, the date that it was downloaded.
3. ```result```: This is where the the actual processed file goes. For each day of the work create a new subdirectory. Each subdirectory name should be named using the date or by number separated by hyphen, like this:
```20140930-parse_pfam_files``` or ```01-parse_pfam_files```.
4. ```doc```: If you are using ```knitr```, put ```.Rmd``` file here. You can also use a simple text file here that describes contains the note of the project.

## Optional directories
Depending on the project, you might have two more directories: ```figs``` and ```tables```. You should do a symbolic link to all figures and tables that will go to the final report in these directories. Each figures should be generated using separate scripts. 

# Special consideration for R project

## RMD Files
The primary means for writing your documentation for the project should be a single .RMD file for the whole project. This file should be present in the ```doc``` directory of the project. Your RMD files should have the following sections structure:

1. List of tables: Should contain a single table containing the following columns: "Filename", "Location", "Description".
2. List of scripts: Should contain a single table of all the scripts used in the project. The table columns are "Scriptname", "location", "Description", "Input", "Output".
2. 



# Driver scripts
Whenever you are running a software, never use command line arguments directly. Always use a ```bash``` script or a ```makefile``` for running your software. This becomes a permanent record of how you ran a particular command. Each subdirectory of the ```result``` directory should contain this script. If you are using bash script then name this driver script as ```run.sh```. If you are using ```make``` then simple call it a ```Makefile```.

# Some other things
Never uncompress a compressed files. Use commands like ```zcat, bzcat, xzcat``` to read files. Never store any files in the ```data``` directory uncompressed. Use parallel versions like ```pigz, lbzip2, pxz``` to compress those files.   

