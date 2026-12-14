# Criando um container MariaDB

### Sumário
- [Descrição](#descrição)
- [Prática com docker run](#prática-com-docker-run)
- [Prática com compose file](#prática-com-compose-file)

---

### Descrição

Neste artigo será mostrado como criar um container **MariaDB** pegando uma imagem oficial do Docker Hub.

[Link do MariaDB no Docker Hub](https://hub.docker.com/_/mariadb).

---

### Prática com docker run

Para usar o MariaDB em containers Docker

```bash
docker image ls

docker image pull mariadb:11.8.9-ubi9

docker image ls

docker run -dit --name mariadb-11 -p 3306:3306 -e MARIADB_ROOT_PASSWORD=senha_forte mariadb:11.8.9-ubi9

docker container ls -a

docker exec -it mariadb-11 bash

env

mariadb -u root -p$MARIADB_ROOT_PASSWORD

show databases;

create database nome_base_de_dados;

show databases;

exit
```

---

### Prática com compose file

```bash
docker image ls

vim compose.yaml
```

Conteúdo do compose.yaml:

```yaml
services:
  mariadb:
    container_name: mariadb-11
    image: mariadb:11.8.9-ubi9
    environment:
      MARIADB_ROOT_PASSWORD: senha_forte
    ports:
      - "3306:3306"
    volumes:
      - mariadb11_data:/var/lib/mysql
    restart: unless-stopped

volumes:
  mariadb11_data:
```

Continuando os comandos:

```bash
docker compose up -d

docker container ls -a

docker exec -it mariadb-11 bash

env

mariadb -u root -p$MARIADB_ROOT_PASSWORD

show databases;

create database nome_base_de_dados;

show databases;

exit
```

---
