FROM postgres:13

ENV POSTGRES_USER=backstage_user
ENV POSTGRES_PASSWORD=backstage_password
ENV POSTGRES_DB=backstage_db

EXPOSE 5432

COPY init.sql /docker-entrypoint-initdb.d/