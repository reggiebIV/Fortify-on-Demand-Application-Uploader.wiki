The uploader script does provide help information. To access that, run:

UploadApps --help or UploadApps -h

At the command line. 

To run the script without filling out the dynamic scan fields would look like the following:

UploadApps “C:/Location/Of/Spreadsheet/filename.xlsx” “[API-Key]” “[API-Secret]”

To run the script while also filling out the dynamic scan fields would look like the following:

UploadApps “C:/Location/Of/Spreadsheet/filename.xlsx” “[API-Key]” “[API-Secret]” -d
