### Helpfull links: 
* [Identity Management with OpenIDM](https://www.forgerock.com/products/identity-management/)
* [Download OpenIDM](https://backstage.forgerock.com/#!/downloads) (used Version 3.1.0)
* [OpenIDM Installation Guide](http://openidm.forgerock.org/doc/bootstrap/install-guide/)
* [OpenIDM Integrator Guide](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/)

1. For OpenIDM installation download the *.zip File from the [Forgerock Website](https://backstage.forgerock.com/#!/downloads/OpenIDM/OpenIDM%20Enterprise/3.1.0/OpenIDM%203.1.0/zip#list)
2. Unzip the folder to desired path
3. Run the _../openidm/startup.bat_ File to start OpenIDM

OpenIDM will try to use port 8080 for HTTP connections. If this port is already in use, that can be changed by editing the ./openidm/conf/boot/boot.properties file.

If OpenIDM runs, you can access the Dashboard for 
### admins: ...:8443/admin 
(By default, OpenIDM listens for HTTP and HTTPS connections on ports 8080 and 8443, respectively. To change the default port, edit the ../openidm/conf/boot/boot.properties)
  initial credentials: 
* username: openidm-admin 
* pw: openidm-admin

### users: ...:8443/openidmui/index.html