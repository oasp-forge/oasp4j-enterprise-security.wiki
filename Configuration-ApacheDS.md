### Helpfull Links: 
* [ApacheDS Users Guide](https://directory.apache.org/studio/users-guide.html)
* [LDAP for Rocket Scientists](http://www.zytrax.com/books/ldap/)
* [LDAP Attributes and ObjectClasses](http://www.zytrax.com/books/ldap/ape/)

After ApacheDS is installed follow following steps: 

1. Start ApacheDS with .../ApacheDirectoryStudio/ApacheDirectoryStudio.exe
2. Create a new ApacheDS Server
![Step 1](http://fs2.directupload.net/images/150804/vmyv858p.jpg)
![Step 2](http://fs2.directupload.net/images/150804/jtzhos8l.jpg)

3. After the Server is created, with doubleclick your new Server to see and adjust the config file
![Step 3](http://fs1.directupload.net/images/150804/ybbxbeos.jpg)

4. The "Partition"-Tab is for creating or editing partitions. [More Info](https://directory.apache.org/apacheds/basic-ug/1.4.3-adding-partition.html). 
![Step 4](http://fs1.directupload.net/images/150804/aaqp37hx.jpg)

5. After saving your configuration of the server, start the server. 
![Step 5](http://fs2.directupload.net/images/150804/33rpbnrt.jpg)

6. Create a new connection. Default DN of the Server: _uid=admin, ou=system_ Password: _secret_
![Step 6](http://fs1.directupload.net/images/150804/nqwoxziv.jpg)
![Step 7](http://fs1.directupload.net/images/150804/bch8mgsv.jpg)
![Step 8](http://fs1.directupload.net/images/150804/zuneafez.jpg)

7. To adjust the LDAP Structure select your DN and update attributes, etc.

* Right-click "dc=sixgems,dc=org" > New > New Context Entry
* Use existing entry as template "dc=sixgems,dc=org"
* Click "domain" > Remove, then select "organizationalUnit" > Add
* Add "ou=[your organizational unit's name]," before the "dc=sixgems,dc=org" > Next > Finish

Structure of "dc=sixgems,dc=org".
![Step 9](http://fs1.directupload.net/images/150804/2dfr7svv.jpg)

Structure of "ou=People,dc=sixgems,dc=org" organisational unit. Do not forget to delete "domain"-objectClass, otherwise you will get an error notification.
![Step 9a](http://fs1.directupload.net/images/150912/xeqjatwk.jpg)

Structure of your user. 
![Step 10](http://fs1.directupload.net/images/150804/8bqup6xp.jpg)

8. For uploading an *.ldif file the structure of your configured DN have to be the same as the structure of the *.ldif file. [More Infos](https://directory.apache.org/apacheds/basic-ug/2.1.1-adding-entries.html).
