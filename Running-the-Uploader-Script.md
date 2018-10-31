## What to run
Note that this document assumes that you are running the windows executable file located at /dist/UploadApps/

The file is called UploadApps.exe and can be run without installing any other prerequisites on a Windows machine. You can modify and run the UploadApps.py file that is found at the root of the project, but you will have to have Python and the project's dependencies installed to do so. If you are on a Windows machine, I recommend you use the .exe file which has been compiled with pyinstaller. 
## Running the Script
The uploader script does provide help information. To access that, from the command line in the aforementioned directory run:

UploadApps --help or UploadApps -h

At the command line. 

To run the script without filling out the dynamic scan fields would look like the following:

UploadApps “C:/Location/Of/Spreadsheet/filename.xlsx” “[API-Key]” “[API-Secret]”

To run the script while also filling out the dynamic scan fields would look like the following:

UploadApps “C:/Location/Of/Spreadsheet/filename.xlsx” “[API-Key]” “[API-Secret]” -d
