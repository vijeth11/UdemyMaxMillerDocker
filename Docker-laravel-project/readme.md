#### Commands used to run the application 

- Create the laravel project in the src using compose

<code> docker-compose run --rm composer create-project --prefer-dist laravel/laravel . </code>

- Migrate the db using artisan

<code> docker-compose run --rm artisan migrate </code>

- run the application

<code> docker-compose up -d --build server </code>

- to stop the server

<code> docker-compose down </code>