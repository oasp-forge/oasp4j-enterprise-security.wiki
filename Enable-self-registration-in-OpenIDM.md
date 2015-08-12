OpenIDM Integrators Guide chapter: [Overview of the Self-Service UI](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/#ui-overview)

To enable self-registration for users open ../openidm/conf/ui-configuration.json file

`{`

    `"configuration" : {`

        `"selfRegistration" : true,`

Set "selfRegistration" to true.

Now users can make a self registration for the System and can access it at _..:8443/openidmui/index.html#login/_
![Self Registration](http://fs2.directupload.net/images/150812/cskq48r2.jpg)

* The UI Path for users can be changed under _../openidm/conf/ui.context-enduser.json_. Change the setting as followed `"urlContextRoot" : "/desiredurl"`. <br>More Infos: [Integrators Guide: UI Path](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/#ui-path).
* The UI Design of User Login Page can be changed under _../openidm/openidm/conf/ui-themeconfig.json_. <br>More Infos: [Integrators Guide UI-Customizing](http://openidm.forgerock.org/doc/bootstrap/integrators-guide/#ui-customizing)