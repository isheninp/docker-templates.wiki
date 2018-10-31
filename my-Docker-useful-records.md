### How to backup postgres db using docker

docker-compose run db pg_dump -h db -U postgres art_production | gzip -9 > backup_folder/backup_file.sql.gz

docker-compose run db pg_dump -h db -U postgres art_production | gzip -9 > backup_folder/db-name."$(date +%Y%m%d-%H%M%S)".sql.gz

### How to restore postgres db using docker
