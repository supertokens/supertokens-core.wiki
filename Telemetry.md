To help us improve **SuperTokens**, we collect anonymous usage metrics. 

**WE DON'T COLLECT ANY CUSTOMER DATA**

## Usage metrics
At present SuperTokens simply sends a periodic ping (every 24 hours) to our API with the SuperTokens version indicating that the server is alive.

## You can disable it by
#### Using Docker
Pass `DISABLE_TELEMETRY=true` as an env variable in the docker run command

#### Not using Docker
Set `disable_telemetry: true` in config.yaml.

--------------
More information about this can be found here in [this issue](https://github.com/supertokens/supertokens-core/issues/116).