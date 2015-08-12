OpenIDM Integrators Guide chapter: [Overview of the Self-Service UI](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/#ui-overview)

To enable self-registration for users open ../openidm/conf/ui-configuration.json file

`{`

    `"configuration" : {`

        `"selfRegistration" : true,`

`... `   

Set "selfRegistration" to true.

Now users can make a self registration for the System and can access it at _..:8443/openidmui/index.html#login/_
![Self Registration](http://fs2.directupload.net/images/150812/cskq48r2.jpg)