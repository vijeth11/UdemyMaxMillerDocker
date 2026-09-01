### docker build command

docker build -t feedback:ev .

### docker run command with volume, mount (read only i.e :ro), env (inside docker file)

docker run -p 3000:80 -d --rm --name feedback_container -v feedback:/app/feedback -v "D:\GitHub\UdemyMaxMillerDocker\data-volumes-dockerfile:/app:ro" -v /app/node_modules -v temp:/app/temp feedback:env

### docker run with env file explicit (--env-file) 

docker run -p 3000:9000 -d --rm --name feedback_container --env-file ./.env -v /app/feedback -v "D:\GitHub\UdemyMaxMillerDocker\data-volumes-dockerfile:/app:ro" -v /app/node_modules -v /app/temp feedback:env

