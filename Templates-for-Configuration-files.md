## Configuration Files for the Web app
### capsid-config.groovy
    /* *** Config.groovy ******************************************************* */
    appName = 'capsid'

    grails.project.groupId = capsid // change this to alter the default package name and Maven publishing destination
    grails.mime.file.extensions = true // enables the parsing of file extensions from URLs into the request format
    grails.mime.use.accept.header = false
    grails.mime.types = [html: ['text/html', 'application/xhtml+xml'],
		xml: ['text/xml', 'application/xml'],
		text: 'text/plain',
		js: 'text/javascript',
		rss: 'application/rss+xml',
		atom: 'application/atom+xml',
		css: 'text/css',
		csv: 'text/csv',
		all: '*/*',
		json: ['application/json', 'text/json'],
		form: 'application/x-www-form-urlencoded',
		multipartForm: 'multipart/form-data'
    ]

    // URL Mapping Cache Max Size, defaults to 5000
    //grails.urlmapping.cache.maxsize = 1000

    // The default codec used to encode data with ${}
    grails.views.default.codec = "none" // none, html, base64
    grails.views.gsp.encoding = "UTF-8"
    grails.converters.encoding = "UTF-8"
    // enable Sitemesh preprocessing of GSP pages
    grails.views.gsp.sitemesh.preprocess = true
    grails.gsp.enable.reload = true
    // scaffolding templates configuration
    grails.scaffolding.templates.domainSuffix = 'Instance'

    // Set to false to use the new Grails 1.2 JSONBuilder in the render method
    grails.json.legacy.builder = false
    // enabled native2ascii conversion of i18n properties files
    grails.enable.native2ascii = true
    // whether to install the java.util.logging bridge for sl4j. Disable for AppEngine!
    grails.logging.jul.usebridge = true
    // packages to include in Spring bean scanning
    grails.spring.bean.packages = []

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

    // log4j configuration
    log4j = {
        // Example of changing the log pattern for the default console
        // appender:
        //
        //appenders {
        //    console name:'stdout', layout:pattern(conversionPattern: '%c{2} %m%n')
        //}

        error 'org.codehaus.groovy.grails.web.servlet',  //  controllers
              'org.codehaus.groovy.grails.web.pages', //  GSP
              'org.codehaus.groovy.grails.web.sitemesh', //  layouts
              'org.codehaus.groovy.grails.web.mapping.filter', // URL mapping
              'org.codehaus.groovy.grails.web.mapping', // URL mapping
              'org.codehaus.groovy.grails.commons', // core / classloading
              'org.codehaus.groovy.grails.plugins', // plugins
              'org.codehaus.groovy.grails.orm.hibernate', // hibernate integration
              'org.springframework',
              'org.hibernate',
              'net.sf.ehcache.hibernate'

        warn 'org.mortbay.log'
        //debug  'org.springframework.security'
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
    

    // UI Performance
    uiperformance.enabled = false
    uiperformance.bundles = [
    	    [type: 'css',
    	     name: 'main',
	     files: ['main']]
    ]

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
