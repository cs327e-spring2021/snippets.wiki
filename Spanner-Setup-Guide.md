Follow this guide to set up your Spanner environment for this class. 

Note that we will be using the Spanner emulator so this is not a one-time set up. You'll need to redo some of the same steps each time you stop and restart the environment. The steps that are marked as _skipped_ only need to be run the first time. The steps that are not marked, need to be run each time you restart your jupyter instance. 

### Install and Configure the Spanner Emulator:
1. Start up your Jupyter notebook instance and open a terminal window. Run the following commands in the terminal: 
1. `sudo apt-get install google-cloud-sdk-spanner-emulator` _(skip this step after initial setup)_
1. `gcloud beta emulators spanner start &`

Once you see `Cloud Spanner emulator running, REST server listening at localhost:9020, gRPC server listening at localhost:9010`, press Enter to return to the shell prompt. 

4. `gcloud config configurations create emulator` _(skip this step after initial setup)_

Expected output:<br>
`Created [emulator].`<br>
`Activated [emulator].`<br>

5. `gcloud config configurations activate emulator`
6. `gcloud config set auth/disable_credentials true`
7. `gcloud config set project {your_project_id}` 

Expected output:<br>
`Updated property [core/project].`<br>
`WARNING: You do not appear to have access to project [{your_project_id}] or it does not exist.`<br>

8. `gcloud config set api_endpoint_overrides/spanner http://localhost:9020/`
9. `gcloud spanner instance-configs list`

Expected output: <br>
| NAME            | DISPLAY_NAME             |
| :-------------- | ------------------------ |
| emulator-config | Emulator Instance Config |

### Create Spanner instance and database:
1. `gcloud spanner instances create span-instance --config=emulator-config --description="Spanner Test Instance" --nodes=1`

Expected output: <br>
`Creating instance...done.`

2. `gcloud spanner databases create test-database --instance span-instance --ddl "CREATE TABLE T1 (Key INT64, Value STRING(MAX)) PRIMARY KEY (Key)"`

Expected output: <br>
`Creating database...done.`

3. `gcloud spanner rows insert --table=T1 --database=test-database --instance=span-instance --data=Key=1,Value=TestValue1`

4. `gcloud spanner databases execute-sql test-database --instance span-instance --sql "select * from T1"`

Expected output: <br>
| Key  | Value      |
| :--- | ---------- |
| 1    | TestValue1 |

### Install Go (needed to run Spanner-cli): _(skip this section after initial setup)_
1. `curl -O https://storage.googleapis.com/golang/go1.15.2.linux-amd64.tar.gz` 
1. `tar -xvf go1.15.2.linux-amd64.tar.gz` 
1. `sudo chown -R root:root ./go` 
1. `sudo mv go /usr/local` 

Add variables to your .bash_profile: _(skip this section after initial setup)_<br> 
`export GOPATH=$HOME/go`<br>
`export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin`<br>
`export SPANNER_EMULATOR_HOST="localhost:9010"`<br>

5. `source .bash_profile`
6. `go help`

### Install and configure Spanner cli: 
1. `go get -u github.com/cloudspannerecosystem/spanner-cli` _(skip this step after initial setup)_

Be patient. This command may take a couple minutes to run. <br>

2. `spanner-cli -p {your_project_id} -i span-instance -d test-database`

Expected output: <br>
`Connected.` <br>

3. In the Spanner cli, run `show tables;`

Expected output:<br>
+-------------------------+<br>
| Tables_in_test-database |<br>
+-------------------------+<br>
| T1                      |<br>
+-------------------------+<br>
1 rows in set (0.00 sec)<br>

4. In the Spanner cli, run `select * from T1;`

Expected output:<br>
+-----+------------+<br>
| Key | Value      |<br>
+-----+------------+<br>
| 1   | TestValue1 |<br>
+-----+------------+<br>
1 rows in set (336.143us)<br>

5. In the Spanner cli, run `exit;` to quit
