# Criando um container PostgreSQL

### Sumário
- [Descrição](#descrição)
- [Prática com docker run](#prática-com-docker-run)
- [Prática com compose file](#prática-com-compose-file)

---

### Descrição

Neste artigo será mostrado como criar um container **PostgreSQL** pegando uma imagem oficial do Docker Hub.

[Link do PostgreSQL no Docker Hub](https://hub.docker.com/_/postgres).

---

### Prática com docker run

Para usar o PostgreSQL em containers Docker

```bash
docker image ls

docker image pull postgres:14-alpine

docker image ls

docker run -dit --name postgres-14 -e POSTGRES_PASSWORD=senha_forte postgres:14-alpine

docker container ls -a

docker exec -it postgres-14 bash

env

psql -U postgres

\l+

create database nome_base_de_dados;

\l+

\q

exit
```

---

### Prática com compose file

Começando os comandos:

```bash
docker image ls

vim compose.yaml
```

Conteúdo do compose.yaml:

```yaml
services:
  postgres:
    container_name: postgres-14
    image: postgres:14-alpine
    environment:
      POSTGRES_PASSWORD: senha_forte
    ports:
      - "5432:5432"
    volumes:
      - postgres14_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    restart: unless-stopped

volumes:
  postgres14_data:
```

Continuando os comandos:

```bash
docker compose up -d

docker container ls -a

docker exec -it postgres-14 bash

env

psql -U postgres

\l+

create database nome_base_de_dados;

\l+

\q

exit
```

---
