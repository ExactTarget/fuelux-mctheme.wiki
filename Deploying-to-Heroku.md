If you deploy this front-end library to Heroku, the `Procfile` will fail unless the application configuration variables have been set to install the node `devDependencies` from `package.json`.

To install these node modules, run `heroku config:set npm_config_production=false` from the command line.