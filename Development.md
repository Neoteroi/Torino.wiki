## How to configure a development environment

### Requirements and recommended tools

* Python 3.8
* Node.js 14.3.0
* nvm (recommended)
* Visual Studio Code

### Using PostgreSQL

This page documents how to connect to a development instance of the PostgreSQL
database using pgAdmin with Docker. When developing web applications, it is
often useful to connect directly to the development environment database, for
example to inspect the shape of the database after running migrations.

Run an instance of pgAdmin, mapping the local port 8080 to the container's port
80 (change the local port as desired).

```bash
docker run -p 8080:80 \
  -e 'PGADMIN_DEFAULT_EMAIL=user@domain.com' \
  -e 'PGADMIN_DEFAULT_PASSWORD=SuperSecret' \
  -d dpage/pgadmin4
```

##TODO...