## Create Node application without installing node

- Build a docker image with node

- Run the entry point command of app initialization with bind mount volume attached to current directory and entry point set to "npm" (so when you add init at the end of the docker run command it basicaly means npm \<cmd>)
    
    <code> docker run -it -v "D:\GitHub\UdemyMaxMillerDocker\docker-utiliy-container:/app" node-util init </code>

- Or create docker compose file with stdin and tty as true and the use below command not up (as it will just create container does not interact) 
    Note: npm here refers to service name defined in docker-compose yaml file not actual npm 

    <code> docker-compose run npm init </code>


