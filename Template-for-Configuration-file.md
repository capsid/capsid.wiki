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