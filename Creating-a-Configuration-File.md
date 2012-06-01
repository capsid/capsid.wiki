This configuration file is used to customize the settings of the web application. The following settings are covered by this file:

- [Setting the URL](#url)
- [LDAP server settings](#ldap)
- [Mail server settings](#mail)
- [Database server settings](#db)

### <a name="url">Setting the URL</a>

By default the application's url is set to `http://localhost:8080/capsid`, but it can be changed with the following lines: 

```groovy
// set per-environment serverURL stem for creating absolute links
environments.production.grails.serverURL = "http://your.webserver.org:8080/capsid"
```

### <a name="ldap">LDAP Server Settings</a>

By default the application does not look for an LDAP server, fill in the following settings to configure it for your LDAP server:

```groovy
// Spring Security LDAP Configuration Options:
// http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html
grails.plugins.springsecurity.ldap.context.anonymousReadOnly = true
grails.plugins.springsecurity.ldap.context.server = 'ldap://'
grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='
```

See the [spring-security-ldap][] documentation for more details.

[spring-security-ldap]: http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html

### <a name="mail">Mail Server Settings</a> 

```groovy
// Mail
// To disable email set grails.mail.disabled=true
grails.mail.host = "your.mail.server"
grails.mail.default.from = "capsid@your.webserver.org"
```

### <a name="db">Database Server Settings</a>

By default the database is assumed to be located on the same comptuer as the web application. Change the database location from `localhost:27017` to your server address with the following settings:

```groovy
// MongoDB Server
grails.mongo.host = "your.dbserver.org"
grails.mongo.databaseName = "capsid"
grails.mongo.port = 27107
datasource.grails.gridfs = grails.mongo.databaseName
// Only uncomment these if MongoDB requires authorization
// MongoDB login
//grails.mongo.username = "your_db_username"
//grails.mongo.password = "your_db_password"
```

For more settings see the [Advanced Configuration](http://springsource.github.com/grails-data-mapping/mongo/manual/guide/2.%20Getting%20Started.html#2.3%20Advanced%20Configuration) page for the Grails MongoDB plugin 

For more information on MongoDB's security, see [Security and Authentication](http://www.mongodb.org/display/DOCS/Security+and+Authentication)

## Template

```groovy
/* *** Config.groovy ******************************************************* */
// set per-environment serverURL stem for creating absolute links
environments.production.grails.serverURL = "http://your.webserver.org:8080/capsid"

// Spring Security LDAP Configuration Options:
// http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html
grails.plugins.springsecurity.ldap.context.anonymousReadOnly = true
grails.plugins.springsecurity.ldap.context.server = 'ldap://'
grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='

// Mail
// To disable email set grails.mail.disabled=true
grails.mail.host = "your.mail.server"
grails.mail.default.from = "capsid@your.webserver.org"

/* *** DataSource.groovy *************************************************** */
// MongoDB Server
grails.mongo.host = "localhost"
grails.mongo.databaseName = "capsid"
grails.mongo.port = 27017
datasource.grails.gridfs = grails.mongo.databaseName
// Only uncomment these if MongoDB requires authorization to access
// MongoDB login
//grails.mongo.username = "your_db_username"
//grails.mongo.password = "your_db_password"
```