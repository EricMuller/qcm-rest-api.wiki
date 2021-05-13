
# install postgres container

docker run --name qcm-postgres -p 5433:5432 -e POSTGRES_PASSWORD=postgres -d postgres:10.12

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
# 
docker container ls

docker  container start qcm-postgres