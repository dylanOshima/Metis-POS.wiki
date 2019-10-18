# POS Client App
This app is meant for the customers to input data into the database. It's built with Electron and is meant to be an interface to the server that will be hosted and running remotely. 

## Dependencies
1. `electron`
1. `electron-builder`
1. `electron-is-dev` - used to detect which environment is running
1. `concurrently` and `wait-on` - so that the app waits until it has a connection with the server before opening.
