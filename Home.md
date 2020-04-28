## Create a node and redis docker container that talk to each other

1. Create a directory for the project
2. Create [package.json](https://github.com/emacgithub/docker-node-redis/blob/master/package.json) 
   * It will download express node server and redis client library/dependencies when an `npm install` is run
   * It has a start script that will execute `node index.js` which will start the node server using index.js
3. Create [index.js](https://github.com/emacgithub/docker-node-redis/blob/master/index.js) file that has all the application code.
4. Create [dockerFile](https://github.com/emacgithub/docker-node-redis/blob/master/Dockerfile) to create a express node image
5. Build docker image
   * `docker build . -t nuttyoctopus/docker-node-redis`
6. Get redis image from dockerhub
   * `docker run redis`
7. Create [docker-compose.yml](https://github.com/emacgithub/docker-node-redis/blob/master/docker-compose.yml) to start up a node container and a redis container and allow them to communicate to each other
8. Create an instance of all the containers defined in the docker-compose.yml (node and redis)
   * `docker-compose up` (looks for the docker-compose.yml file in current directory to run against)
9. If you need to rebuild images defined in the docker-compose.yml file then you will need to add `--build` flag to pick up changes
   * `docker -compose up --build`
10. Test the app
    * `localhost:4001`
    * reloading the page should increase the vistor count
11. List the docker compose services running
    * `docker-compose ps` 
12. Stop all docker compose services
    * `docker-compose down`
13. Check that all the services have stopped
    * `docker-compose ps`
   
## Test Restart Policies (on-failure)
   The restart policies options that can be added to the docker-compose.yml file for each container
   [[images/restart-policies.png]]

1.  Add restart policy of on-failure for the node-app
    * [docker-compose.yml](https://github.com/emacgithub/docker-node-redis/blob/master/docker-compose.yml) has a restart policy of `on-failure` for the `node-app`.  If the node-app stops it will restart
2. Change the [index.js](https://github.com/emacgithub/docker-node-redis/blob/master/index.js) file to end the node-app service.  Uncomment out `process.exit(0)`
3. Rebuild the services
   * `docker-compose up --build`
4. Hit the root url that will end the app
   * `localhost:4001`
4. See that the node-app service stopped and restarted
   * `docker-compose ps` (type fast after hitting url to see it stopped)