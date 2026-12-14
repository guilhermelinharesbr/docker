# Criando um container MySQL

### Sumário
- [Descrição](#descrição)
- [Prática com docker run](#prática-com-docker-run)
- [Prática com compose file](#prática-com-compose-file)

---

### Descrição

Neste artigo será mostrado como criar um container **MySQL** pegando uma imagem oficial do Docker Hub.

[Link do MySQL no Docker Hub](https://hub.docker.com/_/mysql).

---

### Prática com docker run

Para usar o MySQL em containers Docker

```bash
docker image ls

docker image pull mysql:5.7

docker image ls

docker run -dit --name mysql-5.7 -e MYSQL_ROOT_PASSWORD=senha_forte mysql:5.7

docker container ls -a

docker exec -it mysql-5.7 bash

env

mysql -p$MYSQL_ROOT_PASSWORD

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
  mysql:
    container_name: mysql-5.7
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: senha_forte
    ports:
      - "3306:3306"
    volumes:
      - mysql57_data:/var/lib/mysql
    restart: unless-stopped

volumes:
  mysql57_data:
```

Continuando os comandos:

```bash
docker compose up -d

docker container ls -a

docker exec -it mysql-5.7 bash

env

mysql -p$MYSQL_ROOT_PASSWORD

show databases;

create database nome_base_de_dados;

show databases;

exit
```

---
