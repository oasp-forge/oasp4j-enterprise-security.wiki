1. Download [OpenDJ 2.6.0.zip](https://backstage.forgerock.com/#!/downloads/OpenDJ) file and unzip the folder to the desired path
2. Follow the QuickSetup installation. At first create the database without entries. Do not start the server automatically
![Installation Guide](http://fs2.directupload.net/images/150310/c57xbgtv.png)
3. Start the server with start-ds.bin file which you can find at .../opendj/bin/start-ds.bin
4. Afterwards start ControlPanel which you can find at .../opendj/bin/ControlPanel
![Control Panel OpenDJ](http://fs2.directupload.net/images/150310/oji2jass.png)
5. Create a new „Basis-DN“ by selecting „Neuer Basis-DN“. If desired, it is possible to generate test users.
![OpenDJ](http://fs1.directupload.net/images/150310/gmay4syu.png)
![OpenDJ Test User](http://fs2.directupload.net/images/150310/yvta9myz.png)
7. For creating a real user select "Einträge verwalten", so you can create a new user by selecting a "Neuer Benutzer" at your created „Basis-DN“.
![OpenDJ new user](http://fs2.directupload.net/images/150310/il98x8ov.png)

OpenDJ is installed and some test users are created. Next step is [connecting OpenAM with OpenDJ](https://github.com/oasp-forge/oasp4j-enterprise-security/wiki/Connecting-OpenAM-with-OpenDJ).
