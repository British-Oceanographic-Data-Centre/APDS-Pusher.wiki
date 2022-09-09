The configuration file is a key part of the file pusher program which contains information as to how the program should run. The configuration file generally keeps information which will stay the same for longer periods of time than the information on the command line. 

The configuration file is in JSON format and is read in at the very beginning of the programs lifespan, with the values in the file being used to set up the rest of the file push process.

The configuration file contains the following information
### Auth0 Tetant (auth0_tenant)
This is used for the authentication step before any files are pushed, and is provided to the user by BODC. It is the link which is displayed on the screen and subsequently visited to pass in a verification code to verify the user.

### Client Id (client_id)
The client ID is unique to each end user and is provided by BODC, the client ID is a crucial piece information in the authentication process.

### Client Secret (client_id)
The client Secret is unique to each end user and is provided by BODC, it accompanies the Client ID and is used for authentication.

### audience Scope (auth2_audience)
The name of application to whom we wish to talk to via the oauth2 standard. This will be given to the user.   

### BODC Archive Url (bodc_archive_url)
This is the url which will be used when performing the actual send of files. Each user may be sending to a different place so the option to provide a custom URL is provided.

### File Formats (file_formats)
The user may pass in a list of glider file formats which will be searched for when traversing the data directory. 
For example if the user passed in [ '.sbd', '.tbd', '.cac.] then only files with these extensions will be sent to the API, everything else will be ignored. This gives the user the ability to store other file types alongside the glider files without worrying about accidentally archiving them.

### Archive Checker Frequency (archive_checker_frequency)
Once a full send of files has taken place, the program will wait in the background for a specified amount of time before scanning the directories again to look for any new files. The time taken in-between sends is controlled by this entry in the config file, and is set in minutes. 

### Save File location (save_file_location)
A file is produced to keep a record of the files that are successfully sent to the API. This option in the configuration file allows the user to choose the location of where this file is to be saved. It must be a valid path, and if not then the program will default to the directory where the glider files are.


### Log File Location (log_file_location)
The log file maintains a record of all system events such as the successful/unsuccessful api calls, information about the running modes and any errors that may occur during the programs run time. This option in the configuration file allows the user to choose the location of where this file is to be saved. It must be a valid path, and if not then the program will default to the directory where the glider files are.
