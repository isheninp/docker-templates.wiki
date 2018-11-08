### How to backup postgres db using docker

docker-compose run db pg_dump -h db -U postgres database | gzip -9 > backup_folder/backup_file.sql.gz

docker-compose run db pg_dump -h db -U postgres database | gzip -9 > backup_folder/db-name."$(date +%Y%m%d-%H%M%S)".sql.gz

add options -v cerbose -b blobs -F c format compressed

docker-compose run db pg_dump -h db -U postgres -b -v art_production | gzip -9 > backup/art-production."$(date +%Y%m%d-%H%M%S)".sql.gz

### How to restore postgres db using docker

gunzip -c backup/art-production.20181031-134754.sql.gz  > backup/art-production.sql

docker-compose run db pqsl -h db -U postgres

drop database art_production

\q

docker-compose run art bundle exec rails db:create

docker-compose run db psql -h db -U postgres art_production <  backup/art_production.sql

### Mysql grant access from network

CREATE USER 'lab'@'%' IDENTIFIED BY 'passwd';

GRANT ALL PRIVILEGES ON lab2.* TO 'lab'@'%';

### access Mysql

docker-compose run mysql mysql -h mysql -uroot -p123456 -P 3306 --protocol=tcp

### Mysql restore from dump
docker-compose run mysql mysql -h mysql -uroot -p123456 -P 3306 --protocol=tcp lab2 < backup/lab.sql