# Docker Setup


## Enviornment variables

set the following env variables:

```
POSTGRES_USER=changeUser
POSTGRES_PASSWORD=changePassword
POSTGRES_DB=n8n

POSTGRES_NON_ROOT_USER=changeUser
POSTGRES_NON_ROOT_PASSWORD=changePassword
```

Optional n8n settings (defaults keep the behaviour of n8n 2.x, so nothing
changes if they are not set):

```
# Allow community packages that are not verified by n8n.
# The default of n8n 3.x is false, here the default stays true.
N8N_UNVERIFIED_PACKAGES_ENABLED=true

# Maximum runtime of a single Code node task in seconds.
# The default of n8n 3.x is 60, here the default stays 300.
N8N_RUNNERS_TASK_TIMEOUT=300
```
