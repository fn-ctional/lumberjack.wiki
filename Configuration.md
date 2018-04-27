You must provide a configuration directory in the same directory as where you run the application. It must contain the following properties files with the following specified fields:

A configuration directory with default values included can be downloaded along with the release.

### application.properties
`server.port: 8080`
_User port 8443 for https connections. This feature is experimental._
`server.ssl.key-store: ${file:./config/keystore}.p12`
_Place you ssl certificate here. Only required for https._

`server.ssl.key-store-password: `
_Only required for https._
`server.ssl.keyStoreType: PKCS12`
_Only required for https._
`server.ssl.keyAlias: `
_Only required for https._

`spring.servlet.multipart.max-file-size: 128KB`
_Maximum size of uploaded CSV files._
`spring.servlet.multipart.max-request-size: 128KB`
_Maximum size of downloaded CSV files._

### database.properties
_This must be a MySQL type database._
`database-ip: `
`database-port: `
`database-name: `
`database-username: `
`database-password: `

### email.properties
`email-host: `
`email-port: `
`email-username: `
`email-password: `

### testdatabase.properties
_This is only necessary if you are running the unit and integration tests. For maximum performance, it is suggested that this runs locally._
`database-ip: `
`database-port: `
`database-name: `
`database-username: `
`database-password: `

### keystore.p12