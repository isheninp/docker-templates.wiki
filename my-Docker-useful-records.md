### How to backup postgres db using docker

docker-compose run db pg_dump -h db -U postgres database | gzip -9 > backup_folder/backup_file.sql.gz

docker-compose run db pg_dump -h db -U postgres database | gzip -9 > backup_folder/db-name."$(date +%Y%m%d-%H%M%S)".sql.gz

add options -v cerbose -b blobs -F c format compressed

docker-compose run db pg_dump -h db -U postgres -b -v art_production | gzip -9 > backup/art-production."$(date +%Y%m%d-%H%M%S)".sql.gz

### How to restore postgres db using docker
