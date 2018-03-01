Docker commands
$ docker stats $(docker inspect -f "{{ .Name }}" $(docker ps -q)) # Check CPU consumption
$ docker stop $(docker ps -aq) # Stop all containers
$ docker rm $(docker ps -aq) # Delete all containers
$ docker rmi $(docker images -q) # Delete all images
$ docker inspect $(docker ps -f name=nginx -q) | grep IPAddress | grep -o -E '[0-9\.]+' # Retrieve an IP Address (here for the nginx container)
PHP commands
$ docker-compose exec php bash # Enter PHP bash
MySQL commands
$ docker-compose exec db mysql --version # Check MySQL version
$ docker-compose exec db mysql -u root -p # Connect to MySQL command line
Redis commands
$ docker-compose exec redis redis-cli # Enter Redis Cli
