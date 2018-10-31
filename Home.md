# Setting up your spreadsheet
The first section of this documentation provides information about setting up the spreadsheet that will be the data source for your upload. The instructions here should be followed precisely. Both in the options that are provided in the spreadsheet cells where options are limited, and the columns must be left in the same order. At the end of this documentation you will find information about running the uploader script. 
## Application Name
**Required **
Description: Name of your application
## Business Criticality
**Required **
Options: High, Medium, Low 
Description: this refers to the importance of the application to your business, and is used to determine things like the star rating required to earn a passing assessment
## Application Type
**Required**
Options: Web/Thick Client, Mobile
Description: This refers to the type of application. You would need to put Web/Thick Client or Mobile here
## Release Name
**Required**
Description: This is the name of the first release that you will create on an application
## SDLC Status
**Required**
Options: Development, QA/Test, Production
Description: This is the status of this release in the applications life cycle
## Release Owner
**Required**
Description: The owner of the application in your system, the user name of the user in FoD should be provided, and the user will need to have access to all applications
## Dynamic Site URL
**Required**
Description: A single URL that describes the overall scope of the dynamic assessment to be performed
Assessment Type
Required
Options: Dynamic, Dynamic+
Description: This is the type of dynamic assessment to be performed
Time Zone
Required
Options: UTC, W. Europe Standard Time, GTB Standard Time, Russian Standard Time, Eastern Standard Time, Pacific Standard Time, Mountain Standard Time, Central Standard Time, Tokyo Standard Time, India Standard Time 
Description: This is the time zone that will be assumed for the site availability. The above options are some of the available time zones, and the list is not exhaustive
Environment Facing
Required
Options: Internal, External
Description: This is how the site is accessed. Internal sites will be those that require some additional way to access such as site to site VPN
Exclusions
Optional
Description: This should be a semi-colon separated list of URLs or strings as a subset of a URL to exclude. 
Site Availability
Optional
Description: If you have limited hours , they should be provided here. Hours should be provided as follows Day1:siteUp-siteDown;Day2:siteUp-siteDown. Example – Sunday:0800-1700;Monday:0900-1500 This would be Sunday 8AM to 5PM and Monday 9AM to 3PM. 
Authentication Mode
Optional
Options: AuthenticationRequired, NoAuthentication, GenerateUniqueAuthentication
If you leave it off, it will be set to none. 
Subscription
Required
Options: True, False
Description: This would be if you want to run the scan as a subscription, versus a single scan that will come with 1 remediation within 30 days of the first scan, and no future scans.
Restrict scan to directory and subdirectories
Optional – defaults to true
Options: True, False
Description: This indicates that you want to limit your scan to only scan below any listed subdirectory. For example, if you use www.example.com/subDirectory Then the scan will only be conducted on /subDirectory and lower. 
Custom Attributes
Optional
Options: The options are customized in the admistration section of the Fortify on Demand Portal. 
Description: For this field, remember to change the name of the column header to the name of the custom attribute that you created in the Fortify on Demand Portal, and if you are using a picklist, the values that you enter in the spreadsheet should match the picklist options that you created. 
Running the Uploader Script
The uploader script does provide help information. To access that, run:
UploadApps --help or UploadApps -h
At the command line. 
To run the script without filling out the dynamic scan fields would look like the following:
UploadApps “C:/Location/Of/Spreadsheet/filename.xlsx” “[API-Key]” “[API-Secret]”
To run the script while also filling out the dynamic scan fields would look like the following:
UploadApps “C:/Location/Of/Spreadsheet/filename.xlsx” “[API-Key]” “[API-Secret]” -d
