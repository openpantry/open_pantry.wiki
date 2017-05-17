So currently when we switch between OS docker gets provisioned differently and causes some issues with mix.lock 
If yo run into a dependencies issue when trying to run up web, then runt he following

`docker-compose down`

run `docker-compose run setup mix deps.get`

the run the necessary migration:

`docker-compose run web mix ecto.migrate`