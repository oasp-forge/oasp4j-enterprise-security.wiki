### Helpfull links: 
* [Identity Management with OpenIDM](https://www.forgerock.com/products/identity-management/)
* [Download OpenIDM](https://backstage.forgerock.com/#!/downloads) (used Version 3.1.0)
* [OpenIDM Installation Guide](http://openidm.forgerock.org/doc/bootstrap/install-guide/)
* [OpenIDM Integrator Guide](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/)
* [OpenIDM Mapping Chapter](http://docs.forgerock.org/en/openidm/2.0.2/integrators-guide/OpenIDM-Integrators-Guide/chap-synchronization.html)

Before connecting OpenIDM to ApacheDS, configure ApacheDS server and a connection, start the server. Since the ApacheDS server is running and OpenIDM is installed a connection between ApacheDS and OpenIDM have to be created. It is possible to configure OpenIDM per config files, but also with the user interface. In this guide you can find the instruction how to create a connection per user interface and how to configure mappings both per user interface and configuration files.

1. Create a connection to your LDAP provider with "New connector". Select as Connection Type "Ldap connection", as Ldap Type "Generic Ldap Configuration" and your Base DN in Base context field. 
![Step 1](http://fs2.directupload.net/images/150807/uyr5g8nz.jpg)
![Step 2](http://fs1.directupload.net/images/150807/a87q5eb4.jpg)

2. After all required data is entered, validate connection with correspondning button on the page bellow. Then select "Add ObjectType" for selecting LDAP Attributes with "Add Property". Do not delete preselected __NAME__ (DN of each Person) and __PASSWORD__ attributes. After all required attributes are added, save your changes with "Save ObjectType and save" on the page below. Click "Add" to create the configured connection.
![Step 3](http://fs2.directupload.net/images/150820/w4u4idsa.jpg)

## Configuration of mapping per configuration file

After a connection to your Identity Provider is created it is possible to make the configuration of mapping per config-file. The path of the config file for the mapping: _../openidm/conf/sync.json_ 

Preconfigured **sync.json**
`{`
    `"mappings" : [`
        `{`
            `"target" : "managed/user",`
            `"properties" : [`
                `{`
                    `"target" : "displayName",`
                    `"source" : "cn"`
                `},`
                `{`
                    `"target" : "givenName",`
                    `"source" : "givenName"`
                `},`
                `{`
                    `"target" : "mail",`
                    `"source" : "mail"`
                `},`
                `{`
                    `"target" : "telephoneNumber",`
                    `"source" : "telephoneNumber"`
                `},`
                `{`
                    `"target" : "sn",`
                    `"source" : "sn"`
                `},`
                `{`
                    `"target" : "userName",`
                    `"source" : "uid"`
                `}`
            `],`
            `"source" : "system/apacheds/__ACCOUNT__",`
            `"policies" : [`
                `{`
                    `"action" : "UPDATE",`
                    `"situation" : "CONFIRMED"`
                `},`
                `{`
                    `"action" : "UPDATE",`
                    `"situation" : "FOUND"`
                `},`
                `{`
                    `"action" : "CREATE",`
                    `"situation" : "ABSENT"`
                `},`
                `{`
                    `"action" : "EXCEPTION",`
                    `"situation" : "AMBIGUOUS"`
                `},`
                `{`
                    `"action" : "CREATE",`
                    `"situation" : "MISSING"`
                `},`
                `{`
                    `"action" : "DELETE",`
                    `"situation" : "SOURCE_MISSING"`
                `},`
                `{`
                    `"action" : "IGNORE",`
                    `"situation" : "UNQUALIFIED"`
                `},`
                `{`
                    `"action" : "IGNORE",`
                    `"situation" : "UNASSIGNED"`
                `}`
            `],`
            `"name" : "sourceApacheds__ACCOUNT___managedUser"`
        `},`
        `{`
            `"target" : "system/apacheds/__ACCOUNT__",`
            `"links" : "sourceApacheds__ACCOUNT___managedUser",`
            `"properties" : [`
                `{`
                    `"target" : "givenName",`
                    `"source" : "givenName"`
                `},`
                `{`
                    `"target" : "sn",`
                    `"source" : "sn"`
                `},`
                `{`
                    `"target" : "cn",`
                    `"source" : "",`
                    `"transform" : {`
                        `"type" : "text/javascript",`
                        `"source" : "source.displayName || (source.givenName + ' ' + source.sn);"`
                    `}`
                `},`
                `{`
                    `"target" : "uid",`
                    `"source" : "userName"`
                `},`
                `{`
                    `"target" : "mail",`
                    `"source" : "mail"`
                `},`
                `{`
                    `"target" : "telephoneNumber",`
                    `"source" : "telephoneNumber",`
                    `"condition" : {`
                        `"type" : "text/javascript",`
                        `"source" : "!!object.telephoneNumber"`
                    `}`
                `}`
            `],`
            `"source" : "managed/user",`
            `"onCreate" : {`
                `"type" : "text/javascript",`
                `"source" : "target.dn = 'uid=' + source.userName + ',ou=People,dc=sixgems,dc=org';"`
            `},`
            `"policies" : [`
                `{`
                    `"action" : "UPDATE",`
                    `"situation" : "CONFIRMED"`
                `},`
                `{`
                    `"action" : "LINK",`
                    `"situation" : "FOUND"`
                `},`
                `{`
                    `"action" : "CREATE",`
                    `"situation" : "ABSENT"`
                `},`
                `{`
                    `"action" : "IGNORE",`
                    `"situation" : "AMBIGUOUS"`
                `},`
                `{`
                    `"action" : "IGNORE",`
                    `"situation" : "MISSING"`
                `},`
                `{`
                    `"action" : "DELETE",`
                    `"situation" : "SOURCE_MISSING"`
                `},`
                `{`
                    `"action" : "IGNORE",`
                    `"situation" : "UNQUALIFIED"`
                `},`
                `{`
                    `"action" : "IGNORE",`
                    `"situation" : "UNASSIGNED"`
                `}`
            `],`
            `"name" : "managedUser_sourceApacheds__ACCOUNT__"`
        `}`
    `]`
`}`

## Configuration of mapping per user interface

3. After the connection is created bidirectional mapping is needed. At one side a mapping from OpenIDM to ApacheDS and the other way around. To create a new Mapping select "New Mapping". 
![Step 4](http://fs1.directupload.net/images/150807/9x6jjm5m.jpg)

4. At first, select ApacheDS as a source - select ApacheDS with "Add to Mapping". As target select the OpenIDM internal user directory "user". Then select "Create mapping" to accomplish the mapping.
![Step 5](http://fs1.directupload.net/images/150807/yewv4e9r.jpg)
![Step 6](http://fs1.directupload.net/images/150807/d75vqexp.jpg)

5. The next step is to create a Mapping from ApacheDS Attributes to Attributes of internal OpenIDM storage, to create the mapping select "Add Property" and add all needed attributes. Save properties, after you are finished.
![Step 7](http://fs1.directupload.net/images/150820/r73exn8y.jpg)
Then policies / rules for actions should be selected like on the picture below
![Step 7a](http://fs1.directupload.net/images/150820/4jasx6m7.jpg)

6. For testing, whether the mapping is successful, select "Correlation" and "Reconcile now". After reconciliation is done, users from ApacheDS should be visible on the page below. Users from ApacheDS can be viewed, but they are not synchronized to OpenIDM. For synchronization see Step 8.
![Step 8](http://fs2.directupload.net/images/150820/zfuf9kt2.jpg)

7. After the mapping ApacheDS to OpenIDM is done, second mapping have to be created. Repeat Steps 3 - 6, but now with Users as a source and ApacheDS as a target. While the mapping is created, it is possible to transform attributes, if its needed
![Step 9a](http://fs1.directupload.net/images/150820/rnmz9abi.jpg)
![Step 9](http://fs1.directupload.net/images/150820/5ss2owya.jpg)
![Step 10](http://fs2.directupload.net/images/150807/66m3xs8u.jpg)

8. When the mapping is done, synchronization have to be activeted, so any changes on the data through OpenIDM is saved to ApacheDS. To achieve it select the "Reconciliation" tab and select "Default Actions" for "Current Policy", save changes. 
![Step 11](http://fs1.directupload.net/images/150820/w8xfga9s.jpg)

9. It is possible to make an automaticaly reconciliation, so OpenIDM storage is automatically synchronized to ApacheDS. Select for both mappings the tab "Scheduling", "Add reconciliation schedule" and select desired interval.
![Step 12](http://fs2.directupload.net/images/150807/yqfkgd2k.jpg)

10. After executing the reconciliation, OpenIDM and ApacheDS is synchronized. If there are some changes in userdata in ApacheDS, OpenIDM synchronizes automaticaly.