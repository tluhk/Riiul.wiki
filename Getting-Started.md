# Frontend

## Prerequisite
* Set the env variables defined in [env variables](https://github.com/tluhk/Riiul/wiki/Getting-Started#env-variables) section

## Start frontend
* Install dependencies: `npm install`
* Set the backend URL env variable (`REACT_APP_API_URL`)
* Start the app: `npm run start`

## Frontend scripts

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint api.common.errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

### `npm run lint`

Runs the eslint checks on the project

## ENV variables

| Variable name | Description | Default |
|:-:|:--|:-:|
| NODE_ENV | Used to set which config template gets used | development |
| REACT_APP_API_URL | Consumed by the frontend app and sets the URL where all backend requests go to | N/A |

> **NB! Only env variables that don't have default are mandatory**

<br>
<br>

# Backend

## Prerequisite

* Create a Postgres database
  * You can use the database service defined inside docker-compose or start one on your computer
* Set the env variables defined in [env variables](https://github.com/tluhk/Riiul/wiki/Getting-Started#env-variables-1) section

## Start
* Install dependencies: `npm install`
* Build the app: `npm run build`
* Run database migrations: `npm run migrations`
* Start the app: `npm run start`
* **NB! whenever new migrations are added `npm run migrate` has to be rerun whenever a new migration gets added**

## Scripts

### `npm run build`

Builds the typescript app to the `dist` folder.

### `npm run migrate:up`

Runs all the migrations inside the `dist/migrations` folder. For this to run `DATABASE_URL` has to be set.

**NB! App has to be built before running this command**

### `npm run start`

Starts the built app

**NB! App has to be built before running this command**

### `npm run start:prod`

runs both the `migrate:up` and `start` script. Used inside deployment.

**NB! App has to be built before running this command**

### `npm run test`

Launches the jest tests

### `npm run migrate:create`

Used to create a new database migration file, example: `npm run migrate:create add-files-table`

### `npm run lint`

Runs the eslint checks on the project

## ENV variables

| Variable name | Description | Default |
|:-:|:--|:-:|
| NODE_ENV | Used to set which config template gets used | development |
| DATABASE_URL | Consumed by the backend app to connect to the database | N/A |
| PORT | Sets the app port | 8080 |
| JWT_TOKEN | Used to sign the JWT token | N/A |
| SALT_ROUNDS | Salt rounds used with password | N/A |
| ROLLBAR_TOKEN | Used to communicate with the rollbar | N/A |

> **NB! Only env variables that don't have default are mandatory**