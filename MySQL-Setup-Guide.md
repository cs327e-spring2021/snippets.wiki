Follow this guide to set up your MySQL and Jupyter environments for this class. 

1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, click on **APIs & Services** and select Library. 
1. Type **Compute Engine API** in the search bar and click the Enable button to enable the API. 
1. Type **Cloud SQL Admin API** in the search bar and click the Enable button to enable the API.
1. From the nav menu, go to **IAM** and find your default Compute Engine service account. Click on the pencil icon next to it and **add** the Storage Admin role. **Do not remove the Editor role**. Save the changes.  
1. From the nav menu, click on **SQL** and then click on Create Instance. 
1. From the create an instance screen, click on **Choose MySQL**. 
1. Name your MySQL instance. For example, mysql. 
1. Set a root password. Make sure you remember it!
1. For region, choose us-central1 (Iowa) and Zone, Any. 
1. For database version, accept the default, MySQL 5.7. 
1. Click on Configuration options. 
1. Expand the Connectivity option and **uncheck Public IP** and **check Private IP**. 
1. Expand the Backups, recovery and high availability option and uncheck Enable point-in-time recovery. 
1. Don't make any other changes. 
1. Click the Create button to create your MySQL instance. 
1. While your MySQL instance is being created, go to the [Jupyter Setup Guide](https://github.com/cs327e-spring2021/snippets/wiki/Jupyter-Setup-Guide) to set up your Jupyter notebook environment. 
1. Once your Jupyter environment is running, go to Jupyter Lab. 
1. Open a terminal window and run `sudo apt-get install default-mysql-client`
1. In your home directory, create a `.my.cnf` file with the following content: (Refer to Piazza post @20 for help!)

`[mysql]`<br>
`user=root`<br>
`password={password}`<br>
`host={private IP address}`<br>

Replace `{password}` with your actual password and `{private IP address}` with the IP address of your MySQL instance. 

21. From terminal, run `chmod 600 ~/.my.cnf` to secure your file. 
22. From terminal, run `mysql` to bring up the mysql client. If you're able to connect to your instance, your environment is set up properly. You should see:

`jupyter@notebook:~$ mysql` <br>
`Welcome to the MariaDB monitor.  Commands end with ; or \g.` <br>
`Your MySQL connection id is 31` <br>
`Server version: 5.7.30-google (Google)` <br>

`Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.` <br>

`Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.` <br>

`MySQL [(none)]> ` <br>

23. Once you have tested connectivity, stop your MySQL instance and Jupyter instance. If you forget to stop those resources, you will quickly run out of GCP credits! You'll need to get in the habit of stopping your resources when you are not using them and then restarting them when you are ready to use them again. 