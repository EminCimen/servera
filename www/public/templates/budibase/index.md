# Budibase on Servera

A low-code builder for internal tools, forms and workflows on your own data. Needs about 4 GB of memory.

- Category: Productivity
- License: GPL-3.0
- Website: https://budibase.com
- Compose file, deployed and checked every night: https://github.com/servera-build/servera/blob/main/templates/budibase/compose.yaml

## What it creates

- Budibase: on its own domain (`budibase/budibase:v4.6.0`)

Generated for it: API_ENCRYPTION_KEY, BB_ADMIN_USER_PASSWORD, COUCHDB_PASSWORD, COUCHDB_USER_KEY, INTERNAL_API_KEY, JWT_SECRET, LITELLM_DB_PASSWORD, LITELLM_MASTER_KEY, LITELLM_SALT_KEY, MINIO_ACCESS_KEY, MINIO_SECRET_KEY, REDIS_PASSWORD.

## The first sign-in

Set BB_ADMIN_USER_EMAIL to your own address before the first deploy, then sign in with the generated BB_ADMIN_USER_PASSWORD from Variables. Change only the password in Budibase after signing in. At each start, Budibase creates an admin from these variables if no user has that email. The first start takes about a minute; the domain answers with an error until then. Needs about 4 GB of memory; 5 GB or more is better.

## Start it

`servera add -t budibase`, or press + on a Servera dashboard and type Budibase.
