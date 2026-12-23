# Portainer

---

### Sumário
- [Descrição](#descrição)
- [Endereços na Web](#endereços-na-web)
- [Instalação](#instalação)

---

### Descrição

O Portainer (portainer\.io) é uma interface gráfica web (painel visual) para gerenciar ambientes de containers, principalmente Docker e Docker Swarm, além de Kubernetes e Podman.
Em vez de rodar tudo por SSH com comandos como `docker ps`, `docker logs` ou editar arquivos Compose manualmente no terminal, você visualiza e opera containers, imagens, volumes, redes e stacks (projetos Compose) pelo navegador.

Tela inicial Portainer versão 2.45.5 LTS:

![portainer_versao_2.45.5_lts.png](/Docker/images/Portainer/portainer_versao_2.45.5_lts.png)

O Portainer é composto por dois elementos: o **Portainer Server** e o **Portainer Agent**. Ambos são executados como contêineres Docker leves em um mecanismo Docker (Docker engine). 

O que o Portainer faz na prática:
- **Gerenciar containers e stacks**: Criar, iniciar, parar, recriar ou remover containers e projetos Docker Compose direto pela interface, além de ver logs em tempo real e abrir um console/shell dentro do container. 
- **Administrar recursos do host**: Listar e limpar imagens, criar/inspecionar volumes e redes Docker, e acompanhar uso básico de recursos.
- **Centralizar múltiplos ambientes**: Conectar mais de um host Docker ou cluster em um único painel usando agentes.
- **Controle de acesso (conforme edição)**: Gerenciar usuários e permissões de acesso aos ambientes.  


Edições principais:
- **Portainer CE** (Community Edition): Versão gratuita e open-source, indicada para uso individual, laboratório/homelab e gerenciamento visual de hosts Docker.
- **Portainer BE** (Business Edition): Versão comercial com recursos corporativos adicionais (como integração com diretórios/SSO, políticas de governança, GitOps e suporte oficial; oferece licença gratuita para até 3 nós).

---

### Endereços na Web

- [Site Portainer](https://www.portainer.io/)
- [Guia de instalação](https://docs.portainer.io/start/install-ce/server/docker/linux)
- [Portainer CE Docker Hub](https://hub.docker.com/r/portainer/portainer-ce)
- [Documentação de como pegar o Token de instalação](https://docs.portainer.io/faqs/installing/setup-token)

---

### Instalação

Para a instalação do Portainer, primeiro é preciso ter o Docker instalado, caso não tenha seguir as orientações da página [Install Docker Engine](https://docs.docker.com/engine/install/).

A documentação de instalação do Portainer CE está disponivel na página [Install Portainer CE with Docker on Linux](https://docs.portainer.io/start/install-ce/server/docker/linux), existem algumas maneiras de fazer esse processo, a que foi escolhida para ficar neste artigo foi usando o compose file. 

Criar uma pasta para o portianer:
```bash
mkdir /opt/portainer
cd /opt/portainer
vim portainer-compose.yaml
cat portainer-compose.yaml
```

```yaml
services:
  portainer:
    container_name: portainer
    image: portainer/portainer-ce:lts
    restart: always
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    ports:
      - 9443:9443
      - 8000:8000  # Remove if you do not intend to use Edge Agents

volumes:
  portainer_data:
    name: portainer_data

networks:
  default:
    name: portainer_network
```

Subindo o container: 

```bash
docker compose -f portainer-compose.yaml up -d
```

Listando o container criado: 

```bash
docker container ls -a
```

![docker_container_ls_pos_subir_o_docker_compose.png](/Docker/images/Portainer/docker_container_ls_pos_subir_o_docker_compose.png)

A instalação está quase completa, agora para acessar a interface web do Portainer, basta digitar o endereço ip da VM e a porta 9443:
- https\://localhost:9443 ou 
- https://ip_da_vm:9443


Será preciso configurar uma senha para o **usuário admin**, essa **senha** deve conter no mínimo 12 caracteres. Além disso é preciso informar o **Setup token**, onde ele será encontrado via docker logs, como pode ser visto na segunda imagem.

![portainer_finalizando_instalacao.png](/Docker/images/Portainer/portainer_finalizando_instalacao.png)


Pegando o token via comando `docker logs portainer`:

![docker_logs_portainer.png](/Docker/images/Portainer/docker_logs_portainer.png)

Após preencher a senha e Setup token clicar em **Create user**. Depois clicar em **Continue**.

Pronto feito isso a instalação do Portainer terá sido realizada com sucesso.

---

[Voltar para o sumário do repositírio no README.md](/README.md)

---
