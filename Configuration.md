You must provide a configuration directory in the same directory as where you run the application. It must contain the following properties files with the following specified fields:

A configuration directory with default values included can be downloaded along with the release.

### application.properties
`server.port: 8443`
_This should be kept at 8443 for https connections._

`server.ssl.key-store: ${file:./config/keystore}.p12`
_Place you ssl certificate here._

`server.ssl.key-store-password: `

`server.ssl.keyStoreType: PKCS12`

`server.ssl.keyAlias: `

`spring.servlet.multipart.max-file-size: 128KB`
_Maximum size of uploaded CSV files._
`spring.servlet.multipart.max-request-size: 128KB`
_Maximum size of downloaded CSV files._

### database.properties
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