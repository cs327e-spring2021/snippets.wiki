Follow this guide to set up your MongoDB environment for this class. 

1. Start up your Jupyter notebook instance and open a terminal window. Run the following commands in the terminal:<br>
2. `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`<br>
3. `sudo apt-get install gnupg`<br>
4. `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`<br>
5. `echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/4.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`<br>
6. `sudo apt-get update`<br>
7. `sudo apt-get install -y mongodb-org`<br>

Note: #5 == a single command (i.e. `/etc/apt/sources.list.d/mongodb-org-4.4.list` is a parameter to `tee`). <br>

Start up MongoDB (mongod service):<br>
8. `sudo systemctl start mongod`<br>
9. `sudo systemctl status mongod`<br>
10. `sudo systemctl enable mongod`<br>

Start using Mongo via the `mongo` shell:<br>
11. `mongo`<br>

Expected output:<br>
`(base) jupyter@notebook:~$ mongo`<br>
`MongoDB shell version v4.4.4`<br>
`connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb`<br>
`Implicit session: session { "id" : UUID("94177966-f212-4294-85ff-78079836ddb7") }`<br>
`MongoDB server version: 4.4.4`<br>
`Welcome to the MongoDB shell.`<br>
`For interactive help, type "help".`<br>

**If you see any errors (instead of the output above), stop here and debug.** <br>

Run the following commands in the mongo shell:<br>
12. `db`<br>
13. `use mydb`<br>
14. `db.mycoll.insertOne({ x: 1, y: 2, z: "hi" })`<br>
15. `show collections`<br>
16. `db.mycoll.find()`<br>