SuperTokens is a full-stack solution. This means that we offer SDKs that integrate with your frontend, your backend and your database. This way, we can make it easy for you to add any aspect of auth to your application.

## Main components
- **SuperTokens core**: This is a Java `HTTP` service that contains the main logic for SuperTokens, and also interacts with a database. Deployment options are listed below. This repository contains the code for this service.
- **Database plugin**: This is a Java extension that "plugs" into the core to provide support for a specific database. We have plugins for [MySQL](https://github.com/supertokens/supertokens-mysql-plugin), [PostgreSQL](https://github.com/supertokens/supertokens-postgresql-plugin), [MongoDB](https://github.com/supertokens/supertokens-mongodb-plugin), and more are on the way. By default, we use an in-memory database using the [SQLite plugin](https://github.com/supertokens/supertokens-sqlite-plugin).

## Other components
TODO

## SuperTokens core deployment options
### Docker
TODO