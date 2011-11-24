## Configuration Files for the Web app
    // set per-environment serverURL stem for creating absolute links
    environments {
        development {
            grails.serverURL = "http://localhost:8080/${appName}"
            js.path = "src"
            js.dojo.path = js.path + "/dojo-sdk"
        }
        test {
            grails.serverURL = "http://localhost:8080/${appName}"
            js.path = js.dojo.path = "release"
        }
        production {
            grails.serverURL = "http://YOURSERVER:8080/${appName}"
            js.path = js.dojo.path = "release"
        }
    }

    // Added by the Spring Security Core plugin:
    grails.plugins.springsecurity.userLookup.userDomainClassName = 'ca.on.oicr.capsid.User'
    grails.plugins.springsecurity.userLookup.authorityJoinClassName = 'ca.on.oicr.capsid.UserRole'
    grails.plugins.springsecurity.authority.className = 'ca.on.oicr.capsid.Role'
    
    // Added by the Spring Security LDAP plugin:
    //grails.plugins.springsecurity.ldap.context.anonymousReadOnly = true
    //grails.plugins.springsecurity.ldap.context.server = 'ldap://'
    //grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
    //grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='
    //grails.plugins.springsecurity.ldap.authorities.groupSearchFilter = 'memberUid={1}'
    //grails.plugins.springsecurity.ldap.authorities.retrieveDatabaseRoles = true

    // Mail
    // If you don't have an email server or don't want to send email to new users (ie. if you use LDAP) set grails.mail.disabled=true
    grails.mail.disabled=true
    grails.mail.host = ""
    grails.mail.default.from = "capsid@YOURSERVER.com"

### capsid-datasource.groovy 
    /* *** DataSource.groovy *************************************************** */
    grails.mongo.host = "YOURSERVER"
    grails.mongo.databaseName = "capsid"
    // MongoDB login
    //grails.mongo.username = ""
    //grails.mongo.password = ""
    
## Configuration Files for the Pipeline
### lookup.csv
The lookup.csv file is used to map the genome headers of your BAM files with the genome's ID in the MongoDB using either the gi or accession number. 

    GENOME_IDENTIFIER_IN_BAM;ACCESSION
    chr1;NC_000001
    chr2;NC_000002
    chr3;NC_000003
    chr4;NC_000004
    ...  
