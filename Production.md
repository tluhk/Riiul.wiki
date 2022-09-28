# Production
This page describes everything related to the production server of Riiul.

## Deployment

### Pipeline flow
When the commit gets pushed to master, it will automatically start a pipeline which will deploy it to production server. The diagram below shows the flow of this pipeline.

![Pipeline Flow)](https://user-images.githubusercontent.com/25078482/192821991-3f4e2016-e219-46ab-b373-69c7d253a239.png)

### Secrets
Some variables cannot be stored inside the config files, these variables are consumed through environment variables. During the "Update env variables" stage in the pipeline, github secret with the name "ENV" gets written into the .env file in the server and then gets consumed by apps.

| Variable name | Description |
|:-:|:--|
| NODE_ENV | Used to set which config template gets used |
| DATABASE_URL | Consumed by the backend app to connect to the database |
| REACT_APP_API_URL | Consumed by the frontend app and sets the URL where all backend requests go to |
| POSTGRES_USER | [Postgres docs](https://hub.docker.com/_/postgres#:~:text=separate%20environment%20variable.-,POSTGRES_USER,-This%20optional%20environment) |
| POSTGRES_PASSWORD | [Postgres docs](https://hub.docker.com/_/postgres#:~:text=on%20container%20startup.-,POSTGRES_PASSWORD,-This%20environment%20variable) |
| POSTGRES_DB | [Postgres docs](https://hub.docker.com/_/postgres#:~:text=for%20more%20details.-,POSTGRES_DB,-This%20optional%20environment) |

<br />
<br />

## How it works?
In the production server, there are four services that are run using docker-compose.

### Services

| Services name | Description | hostname | port |
|:-:|:--|:-:|:-:|
| Database | This service runs the Postgres database the backend uses | database | 5432 |
| Backend | Simple node service, which runs the express application inside | backend | 8080 |
| Frontend | The react app gets built into a static HTML and put inside an Nginx service | frontend | N/A |
| Proxy | A reverse proxy, which passes incoming requests to the frontend and backend. Requests that path starts with "/api" get passed to the backend and the rest are sent to the frontend | N/A | 80 |

### Incoming requerst flow
![Incoming request drawio](https://user-images.githubusercontent.com/25078482/192831708-e499eaf0-47ff-433f-83c8-2ee8e7db0a8c.png)



