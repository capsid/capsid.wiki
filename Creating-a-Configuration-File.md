This configuration file is used to customize the settings of the web application. The following settings are covered by this file:

- Setting the URL
- LDAP server settings
- Mail server settings
- Database server settings

### Setting the URL

By default the application's url is set to `http://localhost:8080/capsid`, but it can be changed with the following lines: 

```groovy
// set per-environment serverURL stem for creating absolute links
environments.production.grails.serverURL = "http://your.webserver.org:8080/capsid"
```

### LDAP Server Settings

By default the application does not look for an LDAP server, fill in the following settings to configure it for your LDAP server:

```groovy
// Spring Security LDAP Configuration Options:
// http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html
grails.plugins.springsecurity.ldap.context.anonymousReadOnly = true
grails.plugins.springsecurity.ldap.context.server = 'ldap://'
grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='
grails.plugins.springsecurity.ldap.authorities.groupSearchFilter = 'memberUid={1}'
grails.plugins.springsecurity.ldap.authorities.retrieveDatabaseRoles = true
```

See the [spring-security-ldap][] documentation for more details.

[spring-security-ldap]: http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html

### Mail Server Settings 

```groovy
// Mail
// To disable email set grails.mail.disabled=true
grails.mail.host = "your.mail.server"
grails.mail.default.from = "capsid@your.webserver.org"
```

### Database Server Settings

By default the database is assumed to be located on the same comptuer as the web application. Change the database location from `localhost` to your server address with the following settings:

```groovy
// MongoDB Settings
grails.mongo.host = "your.dbserver.org"
grails.mongo.databaseName = "capsid"
// Uncomment username and password if the database requires a login
// grails.mongo.username = ""
// grails.mongo.password = ""
```

### Configuration File (Optional)

Next you should move the capsid configuration files. For now lets put them in the same folder as the war file:

    $ mv capsid-config.groovy /DIR_CONTAINING_CAPSID/ 

Now you will need to create two ``ENVIRONMENT VARIABLES`` called ``CAPSID_CONFIG_LOCATION`` and ``CAPSID_DATASOURCE_LOCATION`` that will point to the location of ``capsid-config.groovy`` and  ``capsid-config.groovy`` respectively:

    CAPSID_CONFIG_LOCATION=/PATH_TO_WEBSERVER/capsid-config.groovy

You can add those lines to your ``/etc/environment`` so they are automatically set when the server restarts.

#### LDAP
You can connect to CaPSID using you LDAP server by uncommenting the following lines ``capsid-config.groovy`` and using your LDAP settings:
```groovy
    grails.plugins.springsecurity.ldap.context.anonymousReadOnly = true
    grails.plugins.springsecurity.ldap.context.server = 'ldap://'
    grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
    grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='
    grails.plugins.springsecurity.ldap.authorities.groupSearchFilter = 'memberUid={1}'
    grails.plugins.springsecurity.ldap.authorities.retrieveDatabaseRoles = true
```
See the [spring-security-ldap][] documentation for more details.

[spring-security-ldap]: http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html

#### DataSource
Point the CaPSID webapp to your MongoDB server by editing the following lines in ``capsid-datasource.groovy``:

    grails.mongo.host = "localhost"
    grails.mongo.databaseName = "capsid"
    // Comment username and password if your database doesn't have a login
    grails.mongo.username = ""
    grails.mongo.password = ""

## Template

```groovy
/* *** Config.groovy ******************************************************* */
// set per-environment serverURL stem for creating absolute links
environments.production.grails.serverURL = "http://localhost:8080/${appName}"

// Spring Security LDAP Configuration Options:
// http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html
// grails.plugins.springsecurity.ldap.context.server = 'ldap://0.0.0.0/'
// grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
// grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='

// Mail
// If you don't have an email server set grails.mail.disabled=true
grails.mail.disabled = false
grails.mail.host = "MAILSERVER"
grails.mail.default.from = "capsid@HOSTNAME"

/* *** DataSource.groovy *************************************************** */
grails.mongo.host = "localhost"
grails.mongo.databaseName = "capsid"
// Only uncomment these if MongoDB requires authorization to access
// MongoDB login
//grails.mongo.username = "capsid"
//grails.mongo.password = "capsid"
```
