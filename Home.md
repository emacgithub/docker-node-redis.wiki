# Create a node and redis docker container that talk to each other

1. Create a directory for the project
2. Create [package.json](https://github.com/emacgithub/docker-node-redis/blob/master/package.json) 
   * It will download express node server and redis client library/dependencies when an `npm install` is run
   * It has a start script that will execute `node index.js` which will start the node server using index.js
   * Create [index.js](https://github.com/emacgithub/docker-node-redis/blob/master/index.js) file that has all the application code
   