# POS Client App
This app is meant for the customers to input data into the database. It's built with Electron and is meant to be an interface to the server that will be hosted and running remotely. 

## Developing
1. Start the database with `mongod`
2. Run the server in the main directory with `npm run server`
3. Enter the client directory with `cd client/`
3. Start the react web server with `npm start`
4. Finally you can launch the electron app with `npm run electron-start`

## Building and Packaging
This will create an electron app that acts as an interface with the web server.
1. Enter the client directory with `cd client/`
1. Run `npm run build` to create an electron build
1. Run `npm run package` to start building. This will output the packaged files in the `dist/` folder.

## Dependencies
1. `electron`
1. `electron-builder`
1. `electron-is-dev` - used to detect which environment is running
1. `concurrently` and `wait-on` - so that the app waits until it has a connection with the server before opening.
