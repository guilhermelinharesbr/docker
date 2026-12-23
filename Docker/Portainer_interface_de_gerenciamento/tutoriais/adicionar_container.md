# Adicionar um novo container

---

### Sumário
- [Descrição](#descrição)
- [Prática](#prática)

---

### Descrição

Neste artigo será mostrado como criar um container no Portainer.

---

### Prática

Para adicionar um novo é realizar uma série de passos que serão mostrados nesta seção, o container que será criado será um nginx.

- Fazer o login https://ip_da_vm:9443
- Clicar no menu lateral esquerdo em **containers**
- Clicar em **Add container**
- Preencher similar a imagem abaixo:

![container_name_and_image_portainer.png](/Docker/images/Portainer/tutoriais/container_name_and_image_portainer.png)

- Descer um pouco a tela até chegar no botão **Map additional port**:

![container_port_mapping_portainer.png](/Docker/images/Portainer/tutoriais/container_port_mapping_portainer.png)

- Por último clicar em **Deploy the container**:

![deploy_the_container_portainer.png](/Docker/images/Portainer/tutoriais/deploy_the_container_portainer.png)

Após a criação aparecerá assim:

![container_created_portainer.png](/Docker/images/Portainer/tutoriais/container_created_portainer.png)


- Para testar basta acessar via navegador web o endereço:
http://ip_da_vm

Deverá aparecer algo como:

![welcome_screen_nginx_portainer.png](/Docker/images/Portainer/tutoriais/welcome_screen_nginx_portainer.png)

Pronto, feito isso o container terá sido criado e  validado, vale ressaltar que na tela de criação do container tem diversas outras configurações que podem ser ajustadas.

---

[Voltar para o sumário do repositírio no README.md](/README.md)

---
