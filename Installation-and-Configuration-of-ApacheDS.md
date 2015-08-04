### Apache Directory Studio™
_"The Eclipse-based LDAP browser and directory client"_

Requirements: JRE7 or later

## Installation

1. [Download](https://directory.apache.org/studio/) Apache Directory Studio
2. Extract the folder to the desired path


## Configuration

3. Start ApacheDS with .../ApacheDirectoryStudio/ApacheDirectoryStudio.exe
4. Create a new ApacheDS Server
![Step 1](http://fs2.directupload.net/images/150804/vmyv858p.jpg)
![Step 2](http://fs2.directupload.net/images/150804/jtzhos8l.jpg)

5. After the Server is created, with doubleclick your new Server to see and adjust the config file
![Step 3](http://fs1.directupload.net/images/150804/ybbxbeos.jpg)

6. The "Partition"-Tab is for creating or editing partitions. [More Info](https://directory.apache.org/apacheds/basic-ug/1.4.3-adding-partition.html). 
![Step 4](http://fs1.directupload.net/images/150804/aaqp37hx.jpg)

7. After saving your configuration of the server, start the server. 
![Step 5](http://fs2.directupload.net/images/150804/33rpbnrt.jpg)

8. Create a new connection. Default DN of the Server: _uid=admin, ou=system_ Password: _secret_
![Step 6](http://fs1.directupload.net/images/150804/nqwoxziv.jpg)
![Step 7](http://fs1.directupload.net/images/150804/bch8mgsv.jpg)
![Step 8](http://fs1.directupload.net/images/150804/zuneafez.jpg)

9. To adjust the LDAP Structure select your DN and update attributes, etc.
![Step 9](http://fs1.directupload.net/images/150804/2dfr7svv.jpg)
![Step 10](http://fs1.directupload.net/images/150804/8bqup6xp.jpg)

10. For uploading an *.ldif file the structure of your configured DN have to be the same as the structure of the *.ldif file. [More Infos](https://directory.apache.org/apacheds/basic-ug/2.1.1-adding-entries.html).
