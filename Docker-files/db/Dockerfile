FROM mysql:8.0.33

LABEL "Project"="Docker-Compose-Multiservice-App"
LABEL "Author"="Arshan"

ADD db_backup.sql docker-entrypoint-initdb.d/db_backup.sql
