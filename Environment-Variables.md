## Variables for Application settings

| Name | Description | Type |
| :--- | :--- | :--- |
| `APPLICATION_APPLICATION_KEY` | A Namespace for Database and Cache to distinguish multiple applications in Database and Cache | String |
| `APPLICATION_ACTIVE_DMLS` | defines which DML statements are allowed towards Postgres. The String is parsed by JSON <br />Possible values: `edit`, `create`, `delete`, `login`, `publish`  <br />Example: `["edit", "create"]` | String[''] |
| `APPLICATION_SERVICEWORKER_VERSION` | Part of the cache variable name the client side service worker uses to save ressources. Enables updates of installed clients. | String |
| `MOCK_DATA_ENABLE` | Disables accessing database and cache. Static data is retrieved.<br/>Values: `'true' \| 'false'` | String |
| `LOGGING_SEVERITY_LEVEL` | controls which debug statements are printed by the server.<br/>Values: `'FINEST'\|'FINER'\|'FINE'\|'INFO'\|'DEBUG'`  | String | 
| `PLACEHOLDER` |  |  |
| `PLACEHOLDER` |  |  |


## Authentication related variables

| Name | Description | Type |
| :--- | :--- | :--- |
| `AUTH_OIDC_REDIRECT_URI` (optional) | uri to be used for redirect parameter |  |
| `AUTH_SERVER_SECRET` | used to create server tokens when creating a bearer after successful authentication | String |
| `AUTH_JWT_LIFETIME_SECONDS` | The Lifetime of a generated JWT in Seconds | Integer |
| `GOOGLE_CLIENT_ID` | key to identify the application with Google | String |
| `GOOGLE_CLIENT_SECRET` |secret to prove the identity with Google | String |

## Storage related

### Redis

| Name | Description | Type |
| :--- | :--- | :--- |
| `CACHE_CONTAINER_EXPIRATION_SECONDS` |  |  |
| `CACHE_DATA_INCREMENT` | A Value that is included in all cache keys to allow instand recreation of all keys |  |
| `CACHE_KEY_PREFIX` | A Second namespace inside the Cache to allow multiple Layers like 'prod', 'stage', test', ... | String |
| `REDIS_HOST` |  |  |
| `REDIS_PORT` |  |  |
| `REDIS_PASSWORD` |  |  |
| `` |  |  |
| `` |  |  |


### Postgres

| Name | Description | Type |
| :--- | :--- | :--- |
| `PG_LOCAL_DB` |  |  |
| `PGDATABASE` |  |  |
| `PGUSER` |  |  |
| `PGPASSWORD` |  |  |
| `ENDPOINT_ID` |  |  |
| `PGHOST` |  |  |
| `` |  |  |

