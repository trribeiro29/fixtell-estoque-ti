# Fixtell Estoque TI

Documentação para instalar, acessar e operar o sistema de Estoque e Patrimônio da Fixtell Telecom.

## Acesso em produção

O painel abre em [Estoque TI](https://estoqueti.fixtellnordeste.com.br/painel/login). O acesso usa HTTPS por IPv6 e está sujeito à lista de redes autorizadas no Nginx. Entre com a conta fornecida pela administração do sistema.

O Nginx atende o domínio do Estoque na porta 443 e encaminha as requisições ao aplicativo em `127.0.0.1:8080`. O mesmo servidor atende outros domínios. As regras de acesso do Estoque devem ficar no bloco Nginx desse site.

## Instalação com Docker Compose

Pré-requisitos. Linux amd64, Docker com Compose v2, Bash, OpenSSL e o pacote `fixtell-docker.zip` fornecido pela equipe responsável.

Extraia o pacote em um diretório próprio. Dentro da pasta que contém `compose.yaml`, execute:

```bash
sudo docker load -i fixtell-app.tar.gz
sudo docker image inspect fixtell-app:latest --format '{{.Id}}'
sudo bash iniciar.sh
```

O instalador prepara o `.env` quando necessário, testa a conexão com o PostgreSQL, aplica as migrações e valida a tela local de login. Na primeira instalação, siga as instruções do assistente para criar a conta inicial. Em uma atualização, preserve o `.env`, o nome do projeto Compose e os volumes existentes.

## Configuração do HTTPS

1. Crie o registro `AAAA` do domínio do Estoque apontando para o IPv6 do servidor. Para um site exclusivamente IPv6, publique apenas o `AAAA`.
2. Mantenha a publicação do aplicativo vinculada ao endereço local. Para a porta padrão, a regra do Compose é `127.0.0.1:${APP_PORT:-8080}:80`.
3. Use um bloco HTTPS no Nginx para o domínio do Estoque. Configure `proxy_pass http://127.0.0.1:8080` e encaminhe `Host`, `X-Forwarded-For`, `X-Forwarded-Proto` e `X-Forwarded-Port`. Defina no Nginx os valores que devem chegar ao Laravel.
4. No bloco do Estoque, coloque as diretivas `allow` com os prefixos autorizados antes de `deny all`. Preserve a regra de SSH da administração. Se o Certbot usar HTTP-01, mantenha o caminho `/.well-known/acme-challenge/` acessível na porta 80 para emissão e renovação.
5. Configure `APP_URL=https://estoqueti.fixtellnordeste.com.br` no `.env`. Configure `TRUSTED_PROXY` com o IP de origem que o contêiner vê quando recebe requisições do Nginx. Na topologia Docker atual, confira primeiro o gateway da rede do aplicativo:

```bash
sudo docker compose port app 80
sudo docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{println .Gateway}}{{end}}' \
  "$(sudo docker compose ps -q app)"
```

Depois de ajustar o `.env`, aplique a configuração do aplicativo e valide o Nginx antes de recarregá-lo:

```bash
sudo docker compose config --quiet &&
sudo docker compose up -d --no-deps --no-build app scheduler &&
sudo docker compose exec -T app php artisan config:clear &&
sudo nginx -t &&
sudo systemctl reload nginx
```

O Compose deve mostrar a porta do aplicativo em loopback. De uma rede autorizada, confira a tela de login por HTTPS. De uma rede fora da lista, o Nginx deve devolver HTTP 403.

## Operação e diagnóstico

| Serviço | Função |
| --- | --- |
| `app` | Aplicação Laravel com Apache |
| `db` | Banco PostgreSQL 17 |
| `scheduler` | Execução das tarefas agendadas do Laravel |
| `backup` | Cópias do PostgreSQL e dos arquivos de evidência |

```bash
sudo docker compose ps
sudo docker compose logs --tail=60 app
sudo docker compose logs --tail=40 db scheduler backup
```

- **Imagem ausente**. Carregue `fixtell-app.tar.gz` e execute `iniciar.sh` novamente.
- **HTTP 500 na primeira instalação**. Verifique se o instalador chegou às migrações e consulte os logs da aplicação.
- **Domínio indisponível**. Compare o `AAAA` do resolvedor da rede com o DNS autoritativo. Em caso de `NXDOMAIN` após a criação do registro, verifique o cache do resolvedor.
- **Tela sem formatação**. Verifique no navegador se CSS e JavaScript estão sendo solicitados por HTTPS. Se vários recursos estiverem em HTTP, confira `APP_URL`, `TRUSTED_PROXY` e `X-Forwarded-Proto`. Se apenas um recurso estiver em HTTP, revise a geração da URL desse recurso no aplicativo.

## Backups e atualizações

Os volumes Docker `database`, `evidence` e `backups` guardam o banco, as evidências e as cópias locais. O serviço de backup gera pares de arquivos `.dump` e `.evidencias.tar.gz` e valida a leitura do dump antes de concluir.

Para disparar uma cópia manual:

```bash
sudo docker compose exec -T backup /bin/sh /usr/local/bin/fixtell-backup once
```

Antes de atualizar, copie para um destino protegido o dump, o arquivo de evidências e o `.env` da instalação. Confira o par de arquivos e teste a restauração em um projeto separado. Preserve o nome do projeto Compose para reaproveitar os volumes. Para parar a aplicação, use `sudo docker compose stop`. O comando `docker compose down -v` exclui os volumes do projeto.

Este repositório contém a documentação de operação. A imagem Docker, as credenciais e os arquivos de produção são mantidos no ambiente administrado pela Fixtell.
