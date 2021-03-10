Follow this guide to set up your MongoDB environment for this class. 

1. Start up your Jupyter notebook instance and open a terminal window. Run the following commands in the terminal:

Install MongoDB Community Edition:
2. `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
3. `sudo apt-get install gnupg`
4. `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
5. `echo "deb http://repo.mongodb.org/apt/debian stretch/mongodb-org/4.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`
6. `sudo apt-get update`
7. `sudo apt-get install -y mongodb-org`

Start up MongoDB (mongod service):
8. `sudo systemctl start mongod`
9. `sudo systemctl status mongod`
10. `sudo systemctl enable mongod`

Start using Mongo via the `mongo` shell:
11. `mongo`

Expected output:<br>
`$ mongo`<br>
`MongoDB shell version v4.4.1`<br>
`connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb`<br>
`Implicit session: session { "id" : UUID("6182d945-ee03-4da3-b329-e257b404a23a") }`<br>
`MongoDB server version: 4.4.1`<br>
`Welcome to the MongoDB shell.`<br>
`For interactive help, type "help".`<br>

**If you see any errors (instead of the output above), stop and debug.** <br>

Run the following commands in the mongo shell:
12. `db`<br>
13. `use mydb`<br>
14. `db.mycoll.insertOne( { x: 1 } )`<br>
15. `show collections`<br>
16. `db.mycoll.find()`<br>