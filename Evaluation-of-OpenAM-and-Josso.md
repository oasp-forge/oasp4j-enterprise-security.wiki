# Evaluation and comparison of the access managers OpenAM and JOSSO

### Criteria for the evaluation of each access manager

* Usability 
    * How easy is it to set it up? (e.g. time span to do so)
    * How easy is it to maintain?
        * Install updates
        * User management (add, delete, update)
        * Backup / Rollback
        * How much documentation exist/ Is it good?
* Scalability
    * How good does it scale?
    * What are the limitations?
    * What are the preconditions?
* Security
    * How “safe” is it? (What kind of encryption is used? etc)
    * How “safe” are subfeatures, eg. databases with user data etc.?
    * How “safe” is the infrastructural model? (are database servers separate etc.)
    * Does the login fullfill the protected apps’s security goals?
        * confidentiality
        * integrity
        * availability (standard up-time)
        * non-repudiation

Profitability is not in the evaluation, since we accept only free software into the platform.
Also the evaluation is based on opinions from the internet (as demanded), all with sources.

## OpenAM

Development started as OpenSSO from Sun. Sun dropped the project and ForgeRock revived it in 2010 as OpenAM. It is an “all-in-one”-AM-solution including Authentication, SSO, Authorization, Federation, Entitlements, Adaptive Authentication, Strong Authentication and Web Service Security.

### Usability

Open AM is pretty easy to set up, just by following the [Official Getting-Started Guide](http://docs.forgerock.org/en/openam/12.0.0/getting-started/index.html) and [Official Installation Guide](http://docs.forgerock.org/en/openam/12.0.0/install-guide/index.html), yet it is comprehensive. The guide for the installation within OASP domain is [here](https://github.com/oasp-forge/oasp4j-enterprise-security/wiki/guide-installation). The setup can be done within half an hour, depending on how complicated your desired scenario is, the time rises. 

A raw sketch of a standard setup goes as following: 
* Set up Java Environment.
* Set max filedescriptors per user to >= 64k (for embedded OpenDJ).
* Set up external identity repository (or use embedded OpenDJ). \*
* Set up external configuration data store (or use embedded OpenDJ).
* Download OpenAM software.
* Set up deployment container (e.g. Apache Tomcat).
* Deploy downloaded software (e.g. OpenAM-12.0.0.war).
* Configure as needed.

\* different stores for user/authentication data, such as a mysql db are possible, 
but as of now more of an experimental option, see [example](http://rahul-ghose.blogspot.de/2014/05/openam-database-connectivity-with-mysql.html). Nevertheless authentication via any db or even social networks is no problem, see for possibilites [Defining authentication services](http://docs.forgerock.org/en/openam/12.0.0/admin-guide/index/chap-auth-services.html) and for clarification on the differences between authentication service and user store http://stackoverflow.com/questions/22677152/how-to-configure-ldap-authentication-module-instance-in-openam.

Sources, which attest/show an easy install process:
* https://www.youtube.com/watch?v=DqUcCfty8uw
* http://www.opensourceforu.com/2014/02/setting-openam-web-authentication/

Maintainence can be lengthy dependending on how much servers you have and your configuration/ topology.
Here is a raw sketch for upgrades:
* Prepare your customized OpenAM server .war file.
* Back up the deployment.
* Route client application traffic to another site during the upgrade.
* For servers in the site, stop OpenAM, or if necessary stop the container where OpenAM runs.
* For servers in the site, deploy your customized server .war file.
* For servers in the site, restart OpenAM or the container where it runs.
* For the first server in the site, follow the instructions in the Upgrade Wizard.
* Validate that the service is performing as expected.
* Allow client application traffic to flow to the upgraded site.

Backing / Rollback up is pretty much straight forward, there is the [Guide for Backing Up and Restoring OpenAM Configurations](http://docs.forgerock.org/en/openam/12.0.0/admin-guide/index.html#chap-backup-restore). And for the componenents of OpenAM there are also respective guides:
* [Upgrading Web Policy Agents](http://docs.forgerock.org/en/openam/12.0.0/upgrade-guide/index.html#upgrade-web-policy-agents)
* [Upgrading Java EE policy agents](http://docs.forgerock.org/en/openam/12.0.0/upgrade-guide/index.html#upgrade-java-ee-policy-agents)
* [Upgrade OpenAM tools](http://docs.forgerock.org/en/openam/12.0.0/upgrade-guide/index.html#upgrade-tools)
* [Upgrade OpenAM Distributed Distribution Authentication Server](http://docs.forgerock.org/en/openam/12.0.0/upgrade-guide/index.html#upgrade-das)

The overall amount of official documentation of OpenAM is huge, the parts I read through were very easily comprehensible, as well as detailed. There are guides for installation, upgrading, administration, development and a reference including JavaDoc. If all the documentation does not solve the problems, there is an [official mailing list](https://lists.forgerock.org/mailman/listinfo/openam) one can use and for a lot of special questions on OpenAM answers can be found on StackOverflow, as well as for a lot of detail questions on setting up the environment.

### Scalability

OpenAM scales really good, but only if certain preconditions are met:
* Sticky load balancing is essential
* When session persistence is important, use active replication
* Keep sessions as long lived as possible
* Avoid login floods
* For optimal throughput, disable persistent sessions

Source: https://lirias.kuleuven.be/bitstream/123456789/460755/1/paper.pdf

OpenAM + OpenDJ can handle several million users in an instance.

Sources:
* https://lists.forgerock.org/pipermail/openam/2011-July/002497.html
* https://blogs.kuppingercole.com/kearns/2012/12/04/holy-grail-for-the-cloud/

### Security

Since OpenAM is a based on a lot of other software, the overall security is based mostly on
the security of the underlying layers. Therefore keep especially the Java VM and the web
container always up-to-date. To stay informed on security issues with OpenAM, subscribe to the
the OpenAM mailing list or look at the [OpenAM Security Advisory](https://forgerock.org/category/security-advisory/).

Source: http://www.janua.fr/openam-security/

### General problems

* [Limitations & Known Issues](http://docs.forgerock.org/en/openam/latest/release-notes/index/chap-issues.html)

### All features

(to be filled)

## JOSSO

JOSSOs inception dates back to 2004 and its current versioning structure is quite confusing, since JOSSO1 as well as JOSSO2 are in active use, although JOSSO2 is the successor. JOSSO1 though does not provide all the features necessary for the intended use, e.g. account and entitlement management and storage is left to third-party software components. Moreover neither OpenID nor SAML is possible.

JOSSO2 is the second generation of the JOSSO product line. This generation is an all-in-one solution that enables end-to-end delivery of Internet/Federated Single Sign-On settings. Therefore JOSSO2 should be able to satisfy all needed expectations. JOSSO2 comes in two different editions: community edition (CE) and enterprise edition (EE). Hardened for security and designed to be rock solid stable, EE is offered with a subscription and support package that allows organizations to build their Internet SSO settings on a stable version of the product that is offered over an extended period of time. Although EE has a longer release cycle.

Source: http://docs.atricore.com/josso2/2.4.0/josso-reference-guide/html/en-US/JOSSO_Reference.html

**Since only free software is targeted, the version of choice is JOSSO2 (CE), which from now on will just be regarded as JOSSO.**

### Usability

JOSSO is extremely easy to set up. Just download the current JOSSO package (as of now 2.4.0) and unzip it to the desired location and start the 'atricore' command from the 'bin' folder.

(to be continued)

### Scalability

(to be filled)

### Security

(to be filled)

### General problems

(to be filled)

### All features
* J2EE, Spring and Windows Transparent cross-domain/cross-organization Single Sign-On
* SAML support for seamless Internet/Federated SSO experience
* Bundled with GUI Console for a purely point-and-click setup and administration experience
* Pluggable Framework to allow the implementation of custom identity components using Spring or built-in IoC container.
* "5 minutes" on-the-fly set-up and deployment through custom "enhancement" console
* Runs in Apache Tomcat.
* Runs in JBoss application server.
* Runs in BEA WebLogic 8, 9 and 10 application server
* Runs in Websphere CE application server
* Runs in Apache Geronimo application server
* Runs in Windows IIS as an ISAPI connector
* Runs in any JASPI-compatible (JSR196) container such as JBoss 5 and GlassFish
* Out-of-the-box compatibility with Liferay Portal, JBoss Portal, JBoss GateIn Portal, Alfresco CMS, OpenCMS, Wavemaker and phpBB
* Native Apache Http 2.x support thus enabling transparent SSO with Ruby, PHP, Python, Perl, etc. applications
* Integrates with Spring Security for enabling fine-grained authorization.
* Provides Identity information to Web applications and EJBs through the standard Servlet and EJB Security API respectively.
* Supports Strong Authentication using X.509 client certificates.
* Windows Authentication
* LDAP support for storing user information and credentials.
* Database support for storing user information and credentials.
* Includes virtual directory functionality for allowing authentication against multiple disparate identity silos
* "Remember Me" support
* Password reset support
* Client API for PHP. This allows to build SSO-enabled PHP applications.
* Client API for Microsoft ASP. This allows to build SSO-enabled ASP applications.
* Out-of-the-box branding support
* Compatibility with Apache Pluto Portlet Container
* Standard Based: SAML2, OSGi, JAAS, Web Services/SOAP, EJB, Struts, Servlet/JSP,J2EE.
* 100% Java

## Comparison of special features

## Conclusion

