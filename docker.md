
# install postgres container

docker run --name qcm-postgres -p 5433:5432 -e POSTGRES_PASSWORD=postgres -d postgres:10.12 --restart unless-stopped

# connection psql

docker exec -it qcm-postgres bash

'''
su postgres

psql

\conninfo

\q
'''


# remove postgres container

docker stop qcm-postgres

docker rm qcm-postgres

docker system prune


# useful command

docker ps

# list all containers
docker container ls -a

# start one container
docker  container start qcm-postgres

# update one container
docker container update qcm-postgres --restart unless-stopped

# build app image 

mvn clean package -Dmaven.test.skip=true
docker build -t ericmuller/qcm-rest-api ./qcm-app

# run app image 

docker run --name qcm-rest-api -p 8080:8081 -d # ericmuller/qcm-rest-api

rem docker exec -it qcm-rest-api bash

rem docker history --format "{{.ID}} {{.CreatedBy}} {{.Size}}" qcm-rest-api

# clean

docker volume prune