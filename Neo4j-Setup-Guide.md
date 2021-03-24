Follow this guide to set up your Neo4j environment for this class. 

**Run these commands on your Jupyter notebook instance:**

1. Start up your Jupyter notebook instance and open a terminal window. Run the following commands in the terminal:

2. Install OpenJDK:
`echo 'deb http://ftp.debian.org/debian stretch-backports main' | sudo tee /etc/apt/sources.list.d/stretch-backports.list` <br>
`sudo apt update` <br>
`sudo apt install openjdk-11-jdk` <br>
`java -version`

Expected output: <br>
`openjdk version "11.0.6" 2020-01-14` <br>
`OpenJDK Runtime Environment (build 11.0.6+10-post-Debian-1bpo91)` <br>
`OpenJDK 64-Bit Server VM (build 11.0.6+10-post-Debian-1bpo91, mixed mode, sharing)` <br>

3. Get Neo4j binaries:
`gsutil cp gs://cs327e-open-access/neo4j-community-4.1.3-unix.tar.gz .`<br>
`tar -xvf neo4j-community-4.1.3-unix.tar.gz`<br>

4. Start Neo4j:<br>
`/home/jupyter/neo4j-community-4.1.3/bin/neo4j console`<br>

Expected output: <br>
`Starting Neo4j.` <br>
`WARNING: Max 4096 open files allowed, minimum of 40000 recommended. See the Neo4j manual. ` <br>
`2020-10-13 01:35:16.929+0000 INFO  Starting... ` <br>
`...`<br>
`2020-10-13 01:35:25.300+0000 INFO  Started.` <br>

**Before running steps 5 and 6, open up a new terminal in your notebook. Then, run the following commands in the new terminal without closing the first one off.**

5. Set DB Password:
`/home/jupyter/neo4j-community-4.1.3/bin/neo4j-admin set-initial-password neo4j` <br>


6. Test Database Connection:
`/home/jupyter/neo4j-community-4.1.3/bin/cypher-shell -u neo4j -p neo4j` <br>

Expected output:<br>
`Connected to Neo4j 4.1.0 at neo4j://localhost:7687 as user neo4j.`<br>
`Type :help for a list of available commands or :exit to exit the shell.`<br>
`Note that Cypher queries must end with a semicolon.`<br>

If your connection failed, troubleshoot and resolve before continuing. <br>

_After you set a new password, make sure you change the content following "-p" to your password in step 6 for future connections._

_The following section is **optional**. If you want to be able to visually explore your Neo4j database using a GUI, follow the next few steps. They will need to be run on your laptop or desktop computer. Note: these steps have been tested on OSX, but not Windows. Warning: If you are a Windows user, you may run into some issues._ 

7. Set up SSH tunnel for accessing Neo4j Browser:
- Install the Cloud SDK for your OS. Use the interactive installer from [here](https://cloud.google.com/sdk/docs/downloads-interactive).<br>
- Open a terminal (OSX) or command-line window (Windows) and run `gcloud init`. Go through the prompts by entering your project_id and authenticating with your gmail account. <br>
- Set these 3 environment variables:<br>
  `export PROJECT_ID={your_project_id}` (e.g. cs327e-fa2020)<br>
   `export ZONE={your_zone}` (e.g. us-central1-a)<br>
  ` export INSTANCE_NAME=<your_jupyter_instance>` (e.g. notebook)<br>

Note: The `export` command won't work on Windows. On Windows, you'll need to use `setx` instead as follows: <br>

`setx PROJECT_ID "{your_project_id}"` <br>
`setx ZONE "{your_zone}"` <br>
`setx INSTANCE_NAME "{your_jupyter_instance}"` <br> 

- Set up SSH tunnel: <br>
`gcloud compute ssh --project $PROJECT_ID --zone $ZONE $INSTANCE_NAME -- -L 7474:localhost:7474 -L 7687:localhost:7687 ` <br>

If you get any errors, stop and debug. 

- Open your favorite browser and go to [http://localhost:7474](http://localhost:7474)

**Very important:** each time you restart your Jupyter notebook instance, you'll also need to start up Neo4j and set your SSH tunnel. 