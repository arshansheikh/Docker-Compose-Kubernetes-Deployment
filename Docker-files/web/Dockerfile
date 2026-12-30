FROM nginx

LABEL "Project"="Docker-Compose-Multiservice-App"
LABEL "Author"="Arshan"

RUN rm -rf /etc/nginx/conf.d/default.conf

COPY nginx.conf /etc/nginx/conf.d/multiservice.conf
