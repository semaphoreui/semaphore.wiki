So using the docker CLI I run

docker run -d --name=mysql -p 127.0.0.1:3306:3306 mysql

Unable to find image 'mysql:latest' locally
latest: Pulling from library/mysql
8b87079b7a06: Pull complete 
a3ed95caeb02: Pull complete 
8b31a672b2e4: Pull complete 
f959b6b404b6: Pull complete 
9474f626fd77: Pull complete 
74f2d7dbe92e: Pull complete 
835e527371c9: Pull complete 
aedf162c9fe8: Pull complete 
42dcff656b12: Pull complete 
90549a8ce272: Pull complete 
9534820ec84e: Pull complete 
0aa25bbcb0fe: Pull complete 
Digest: sha256:7008541580459b4de26950b67c7db9b401dc8f215f9c98a975a873244318175d
Status: Downloaded newer image for mysql:latest
30858f9f1b72734b1177bb3072e7d927da77eaf2aa34280136e1c2d8ef2e8c42

So all looks good but then, when I run I get errors
./semaphore_* -setup


 Hello! You will now be guided through a setup to:

 1. Set up configuration for a MySQL/MariaDB database
 2. Set up a path for your playbooks (auto-created)
 3. Run database Migrations
 4. Set up initial seamphore user & password

 > DB Hostname (default 127.0.0.1:3306):     
 > DB User (default root): 
 > DB Password: password
 > DB Name (default semaphore): 
 > Playbook path: /etc/ansible/

 Generated configuration:
 {
 	"mysql": {
 		"host": "127.0.0.1:3306",
 		"user": "root",
 		"pass": "password",
 		"name": "semaphore"
 	},
 	"port": "",
 	"bugsnag_key": "",
 	"tmp_path": "/etc/ansible",
 	"cookie_hash": "Pfh5qpPbb1e6QUBz56b/7fl+xefk04jbWIf44Q34zhM=",
 	"cookie_encryption": "5edmOdaWeFrmlKbndHLmaD72V5uSCJhb157mHArGVuE="
 }

 > Is this correct? (yes/no): yes
 Running: mkdir -p /etc/ansible..
 Configuration written to /etc/ansible/semaphore_config.json..
 Pinging database..

 Cannot connect to database!
 dial tcp 127.0.0.1:3306: getsockopt: connection refused
