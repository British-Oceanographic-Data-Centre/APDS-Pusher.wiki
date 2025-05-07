
The program remains the same for each user, but will run with different user settings, depending on who is using it.

The user will first install the program using the installation instructions provided In the readme file which can be found here: [Readme](https://github.com/British-Oceanographic-Data-Centre/APDS-Pusher/blob/main/README.md)

Once installed, the program is ran entirely from the command line, where the user will initialise the program along with the command line options.

The program requires input from the user in two forms, the command line and the configuration file (detailed here: [About the configuration file](https://github.com/British-Oceanographic-Data-Centre/APDS-Pusher/wiki/Creating-the-Configuration-File)) The command line options are the ones which can generally be expected to change in the short term, whereas the configuration file contains data which is not expected to change in the short term.

## Command line options
|Option             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Example                                                                                                                               |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Mode              | Whether the pusher should be recovery data. <br/> For recovery data, the "recovery" mode should be used. Note: This assumes a zipped file containing all the raw files will be in the data directory (see below for more information about the Data Directory config option).<br/>For other data, the "start" mode should be used.<br/>To stop a deployment in progress, the "stop" command can be used. See the section "Stopping a deployment" below for more information on this.<br/>There are no flags associated with this command, but rather it just accepted as the first argument of the `bodc-archive-pusher`.                                                                                                                                                 | recovery<br/>start<br/>stop                                                                                                           |
| Deployment ID     | This is the Deployment ID for the glider files that are being sent to the BODC Archive API. The deployment ID is used in two places within the program. <br/>Firstly the holdings endpoint is called which returns all the filenames for a specific deployment. When new files are being sent, the deployment ID is used to show the user how many files are already there, and also to check to see if they are about to add any duplicates. It is also used to send a new file to the API, as the deployment ID routes the file to the correct location within the archive.                                                                                                                                                                                             | `--deployment-id "123"`                                                                                                               |
| Data Directory    | The data directory is the place where the actual glider files are located within the machine that is running the pusher. The program will search through this directory in either a recursive or non recursive way (See bullet point 6). <br/>The data directory should be a proper path, for example: '/users/documents/glider-folder/folder1/'. The program will not work correctly if a valid path is not specified.                                                                                                                                                                                                                                                                                                                                                   | `--data-directory "/users/documents/glider-folder/folder1/"`                                                                          |
| Config File       | The config file referenced earlier needs to be referenced in the command line options.<br/>This is because the program will go to the location passed in by the user and will then attempt to read the config file and set up the options for the rest of the program.<br/>The path to the config file should be valid, for example: '/users/documents/config/config_file.json'.<br/>See [Using the Configuration File](https://wiki.noc.ac.uk/spaces/BODC/pages/558733276/Using+the+Configuration+File) for more information on this                                                                                                                                                                                                                                     | `--config-file /data/config.json`                                                                                                     |
| Production        | The users have the option of sending files to the production archive, or the testing archive, and this is determined by the production flag. The flag can be used in two ways:<br/>If --non-production is used, the test archive will be the default place to send files. This is the default, so this option is used if the flags are omitted.<br/>If --production is used, then files are sent to the production archive.                                                                                                                                                                                                                                                                                                                                               | To send files to the production archive:<br/>`--production`<br/>To send filles to the test archive (default):<br/>`--non-production`  |
| Dry Run           | A dry run is a feature of the program which simulates a full file send, and can be used to give the end user a clear picture of what files will go to the archive in a real run of the program.<br/>Running in dry run mode will do the following:<br/>- Inform the user of the dry run mode<br/>- Call the API to show how many files are currently in the archive for the particular deployment ID<br/>- Search the Data Directory for glider files, and indicate if the glider file currently exists in the archive<br/>- If the file does not currently exist in the archive it will indicate that it will be sent<br/>- Once all files are processed, it will show a summary of how many files would have been sent, along with a summary of any duplicates.         | To perform a dry run (Will not send files):<br/>`--dry-run`<br/>To perform a real run (Will send files):<br/>`--no-dry-run`           |
| Recursive         | The recursive option provides an extra layer of functionality when choosing glider files to send. Some users may have a folder which contains sub folders, which then contain glider files. Other users may have folders and sub folders but may not want the sub folders to be searched through. The recursive option allows for 2 modes of operation.<br/>1. Recursive mode - In this mode the data directory will be searched for files, and any subfolders will also be searched<br/>2. Non-Recursive Mode  - In this mode the data directory will be searched for files, but any subfolders will be ignored<br/>By default it is set to --recursive so the data directory will be searched for files along with any sub directories.                                 | To run recursively:<br/>--recursive<br/>To run non-recursively:<br/>--non-recursive                                                   |

---

Once the command line options are established, the program can be ran like the example below:

`bodc-archive-pusher recovery --deployment-id "123" --data-directory "/data/dep-123" --config-file "/data/config.json" --production --no-dry-run`

The example program run shown above is saying the following:
* `recovery` indicates the post-recovery data contents are being pushed.
* Run the program with `123` as the deployment id.
* The directory where the glider files are is  `/data/dep-123`.
* The config file is located at `/data/config.json`.
* The program is sending to the production archive API.
* The program is doing a real send of files, not a dry run.

The user will expect to see an output on the screen which is the authentication step that must be completed before a send of files is attempted. Once the authentication is complete then the program will proceed to the next step. The user will be greeted with 2 pieces of information, and a timeout warning of 900 seconds.

1. A URL to use for authentication (This is powered by Auth0, and the link will take them to a webpage asking for a verification code)
2. A code to use for verification (This code can be copy/pasted and put in the webpage, then they can click 'confirm')

The user will then see some information on the screen to verify the running mode of the program. They will be told if a dry run is occurring, and if they are running in a production setting or not.
The holdings API endpoint is called first which will show how many files are currently in the archive for a particular deployment

**If not running as a dry run:**

The program will then attempt to send each file, receiving a message before each file send, and after a successful file send. If any errors are encountered then this will also be shown.

**If running as a dry run:**

The program will go through each file in the data directory, check to see if it already exists in the archive and will then indicate to the user that this file would have been sent if not in dry-run mode.


Throughout the process there are two types of logging that are maintained.
Save file logs (Only populated with a date/time and filename when a glider file is successfully sent to the Archive)
System logs (Used to keep track of all system events such as errors, running modes, dry runs etc)


**Stopping a deployment**

It is also possible to stop a deployment that is in progress.

To do this, the user needs the `deployment_id `and `config_file `for deployment that is currently running.

If this command is used to start a deployment:

`bodc-archive-pusher start --deployment-id "123" --data-directory "/data/dep-123" --config-file "/data/config.json" --production --no-dry-run`

Then the following command can be ran in a separate terminal window to stop it:

`bodc-archive-pusher stop--deployment-id "123"  --config-file "/data/config.json`