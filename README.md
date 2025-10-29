Projeto de exemplo — Docker

Este repositório contém dois exemplos simples demonstrando como empacotar aplicações Python em contêineres Docker.

Sumário:
- `Exemplo1/` — exemplo com um app aplicação em Streamlit.
- `Exemplo2/` — exemplo de uma Api com FastAPi.

Importante: verifique o conteúdo dos arquivos `Exemplo1/dockerfile` e `Exemplo2/dockerfile` e os arquivos Python (`app.py`, `main.py`) caso precise ajustar portas, variáveis de ambiente ou outros parâmetros.


### Exemplo 1 (presumivelmente Streamlit)

Construir a imagem a partir da pasta `Exemplo1`:

```powershell
# no diretório raiz do projeto
docker build -t dashboard-vendas .
```

Executar o container mapeando a porta 8501 (padrão do Streamlit) para a sua máquina host:

```powershell
docker run -p 8501:8501 -d --name streamlit-app dashboard-vendas
```

Depois, abra no navegador:

http://localhost:8501


### Exemplo 2 (FastApi)

Construir a imagem:

```powershell
docker build -t api-vendas .
```

Executar o container (a porta abaixo é apenas um exemplo — verifique `main.py`/Dockerfile):

```powershell
docker run -p 8000:8000 -d --name fastapi-app api-vendas
```

Abra em:

http://localhost:8000

### Exemplo 3 (Postgres isolado — banco de dados de exemplo)

O `Exemplo3` contém instruções para executar um contêiner PostgreSQL isolado com dados de exemplo. Comandos rápidos:

```powershell
# Iniciar um Postgres local (rodando na sua máquina, mapeando a porta 5432):
docker run --name postgres-dados -e POSTGRES_PASSWORD=segredo -e POSTGRES_USER=analista -e POSTGRES_DB=datawarehouse -p 5432:5432 -d postgres:14.8

# Verificar containers em execução
docker ps

# Entrar no cliente psql dentro do contêiner
docker exec -it postgres-dados psql -U analista -d datawarehouse

# Parar/Start
docker stop postgres-dados
docker start postgres-dados
```

O arquivo `Exemplo3/README.md` inclui um script SQL de exemplo (criação de tabela `vendas` e inserts). Se preferir usar o `docker-compose` (como no `Exemplo4` abaixo), o script `init.sql` será aplicado automaticamente na primeira inicialização do container.

### Exemplo 4 (Stack com docker-compose: banco + API + Dashboard)

O `Exemplo4` é uma stack orquestrada por `docker-compose` (arquivo `Exemplo4/docker-compose.yml`) que provê 3 serviços:

- `db` (Postgres) — expõe 5432 e monta `init.sql` para inicialização
- `api` — serviço da API (construído a partir de `Exemplo4/api`), expõe 8000
- `dashboard` — dashboard (construído a partir de `Exemplo4/dashboard`), expõe 8501

Para subir toda a stack (recomendo executar dentro da pasta `Exemplo4`):

```powershell
cd .\Exemplo4
docker-compose up -d --build
```

Verifique os containers e portas:

```powershell
docker-compose ps
docker ps
```

Logs (em tempo real) do compose:

```powershell
docker-compose logs -f
```

Parar e remover a stack com volumes (útil para re-inicializar o banco):

```powershell
docker-compose down -v
```

Observações:
- O `docker-compose.yml` em `Exemplo4` monta `init.sql` (arquivo `Exemplo4/init.sql`) dentro de `/docker-entrypoint-initdb.d/` do Postgres — portanto, na primeira inicialização o banco será populado com os dados iniciais.
- Se as pastas no repositório estiverem com nomes em maiúsculas (`API` / `Dashboard`), o Docker (no Windows) é tolerante, mas optei por referir os caminhos conforme o `docker-compose.yml` (`./api`, `./dashboard`). Ajuste se necessário.

## Comandos Docker úteis

Parar um container:

```powershell
docker stop exemplo1-container
docker stop exemplo2-container
```

Remover um container:

```powershell
docker rm exemplo1-container
docker rm exemplo2-container
```

Listar containers em execução:

```powershell
docker ps
```

Ver logs do container:

```powershell
docker logs -f exemplo1-container
```

Remover imagem:

```powershell
docker rmi exemplo1-app
```

## Notas e troubleshooting

- Se o build falhar por falta de dependências, abra `Exemplo1/requirements.txt` ou `Exemplo2/requirements.txt` (se existir) e verifique se os pacotes estão listados corretamente.
- Caso as portas não batam com as esperadas, confira os arquivos `app.py`/`main.py` e o `dockerfile` para identificar qual porta o servidor está expondo.
- Para desenvolvimento local sem Docker, crie um virtualenv e instale as dependências com `pip install -r requirements.txt` dentro da pasta do exemplo.

## Próximos passos recomendados

- Adicionar `dockerignore` para reduzir o contexto de build.
- Documentar variáveis de ambiente necessárias nas respectivas pastas (por exemplo, um `README.md` em cada `ExemploX/`).
- Incluir instruções para volumes, persistência de dados e como debugar dentro do container.

---
Generated instructions: build and run each example with Docker; adjust ports and names as needed.
