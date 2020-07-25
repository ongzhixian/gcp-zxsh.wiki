# Datastore emulator

# tldr; Run emulator and hooking application to emulator

gcloud beta emulators datastore start --data-dir=D:\data\datastore --host-port=localhost:38089


gcloud beta emulators datastore env-init --data-dir=D:\data\datastore > set_env.cmd && set_env.cmd

`gcloud beta emulators datastore env-init --data-dir=D:\data\datastore` prints the following:
set DATASTORE_DATASET=zxshell
set DATASTORE_EMULATOR_HOST=localhost:38089
set DATASTORE_EMULATOR_HOST_PATH=localhost:38089/datastore
set DATASTORE_HOST=http://localhost:38089
set DATASTORE_PROJECT_ID=zxshell

You need to set the environment variables before running application to get application connect to datastore emulator.



## Requirements

1. A Java JRE (version 8 or greater)
2. The Google Cloud SDK
3. An application built using the Google Cloud Client Libraries

## Installation

gcloud components install cloud-datastore-emulator

gcloud beta emulators datastore env-init > set_vars.cmd && set_vars.cmd

## Data storage

The emulator simulates Datastore by creating 

/WEB-INF/appengine-generated/local_db.bin 

in a specified data directory and storing data in local_db.bin. 

By default, the emulator uses the data directory ~/.config/gcloud/emulators/datastore/. 

The local_db.bin file persists between sessions of the emulator. 
You can set up multiple data directories and think of each as a separate, local Datastore mode instance. 
To clear the contents of a local_db.bin file, stop the emulator and manually delete the file.

## Start emulator

gcloud beta emulators datastore start [flags]

gcloud beta emulators datastore start --data-dir=D:\data\datastore

--data-dir=[DATA_DIR] 
changes the emulator's data directory. 
The emulator creates the /WEB-INF/appengine-generated/local_db.bin file inside [DATA_DIR] or, 
if available, uses an existing file.

--no-store-on-disk 
configures the emulator not to persist any data to disk for the emulator session.

## Link application to emulator

gcloud beta emulators datastore env-init > set_vars.cmd && set_vars.cmd

set DATASTORE_EMULATOR_HOST=localhost:8432
set DATASTORE_PROJECT_ID=my-project-id

gcloud beta emulators datastore env-init --data-dir=D:\data\datastore

gcloud beta emulators datastore env-init --data-dir=D:\data\datastore > set_vars.cmd && set_vars.cmd


To remove environment variables set in the above:

gcloud beta emulators datastore env-unset > remove_vars.cmd && remove_vars.cmd


