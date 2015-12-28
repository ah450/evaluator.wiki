Environment variables that need to be set

KEY | DESCRIPTION | APPLICABLE ENVIRONMENT
-----|------------|--------------
SECRET_KEY_BASE | Rails secret key for cookie signing| production
JWT_KEY| HMAC key for JWT encoding | Always applicable, but must set in production
DB_NAME| PG database name | production
DB_USER| PG username | production
DB_PASSWORD| PG username password | production
