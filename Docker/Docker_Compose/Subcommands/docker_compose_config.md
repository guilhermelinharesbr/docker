# Docker COMPOSE CONFIG

### Sumário
- [Descrição](#descrição)
- [Sintaxe](#sintaxe)
- [Opções](#opções)
- [Exemplos](#exemplos)

---

### Descrição

O **docker compose config** valida, resolve e exibe a configuração final do seu arquivo compose.yaml antes de você criar ou alterar containers.

Caso _tenha algum erro_ no compose file ele indica o erro, caso _não tenha_ por padrão ele exibe todo o conteúdo do compose file.

---

### Sintaxe

docker **compose config**

---

### Opções

As opções podem ser vistas por meio do comando `docker compose config --help` sendo elas:

- **-q**, **--quiet** -> Apenas valida a configuração, não imprime nada.

---

### Exemplos

Ex:
```bash
docker compose config
```

Ex2:
```bash
docker compose config -q
```

---
