# CLAUDE.md — Projeto BIA

Projeto educacional da Formação AWS (Henrylle Maia). Público-alvo: **alunos em início de jornada**.
Regra de ouro em tudo que for sugerido ou criado: **simplicidade acima de complexidade**.

## Stack

- **Backend:** Node.js 24 + Express 4 (`server.js`, `config/express.js`, `api/`)
- **Frontend:** React 17 + Vite (`client/`), servido pelo próprio Express após o build
- **Banco:** PostgreSQL 17 (compose local) via Sequelize 6
- **Infra:** Docker → ECR → ECS (cluster EC2), pipeline CodePipeline + CodeBuild

## Comandos

```bash
# Rodar local (sobe o banco no Docker, builda o client, migra e inicia)
./rodar_app_local_unix.sh

# Ou tudo via Docker Compose (app em http://localhost:3001)
docker compose up -d --build

# Testes unitários (Jest)
npm test

# Migrations (config em .sequelizerc → database/migrations)
npx sequelize db:migrate

# Build do frontend
npm run build --prefix client
```

Portas: o container escuta em **8080**; o compose publica em **3001** (app) e **5433** (Postgres).

## Rotas para validação

- `GET /api/versao` — health check, **não** usa banco
- `GET /api/tarefas` — lê do PostgreSQL; use para testar conectividade com o RDS

## Banco de dados e credenciais

- Local: credenciais `postgres/postgres` no `compose.yml` (somente desenvolvimento).
- `config/database.js` **suporta** Secrets Manager quando `DB_SECRET_NAME` e `DB_REGION` estão definidas;
  sem elas, usa `DB_USER`, `DB_PWD`, `DB_HOST`, `DB_PORT`.
- Esse suporte existe no código, mas Secrets Manager é estágio avançado do curso:
  **não incluir Secrets Manager em nova infraestrutura** sem o usuário pedir explicitamente.

## Regras para Dockerfile

Antes de criar/alterar: ler `package.json` da raiz e do `client/`, identificar versão do Node,
scripts de build, variáveis de ambiente (ex.: `VITE_API_URL`) e o `Dockerfile` atual.

Obrigatório:
- Imagem base do ECR público: `public.ecr.aws/docker/library/node:XX-slim`
- Atualizar o npm; `WORKDIR /usr/src/app`; instalar `curl` (health check)
- Flags do npm: `--loglevel=error` (e `--legacy-peer-deps` se necessário)
- **Single stage sempre** — nunca multi-stage

Evitar: chmod/chown, usuário não-root, otimizações avançadas de camadas, networking avançado.

Arquivos: **nunca sobrescrever um Dockerfile existente** — criar com outro nome
(ex.: `Dockerfile.new`) e avisar onde foi criado.

Validação: **sempre perguntar** se é para testar. Ao testar:

```bash
docker build -t bia-app .
docker run -p 3001:8080 bia-app
curl http://localhost:3001/api/versao
```

## Regras de infraestrutura AWS

- ECS com cluster de instâncias EC2; começa **sem ALB** e evolui para **com ALB**.
- Instâncias: EC2 do cluster `t3.micro`, RDS `t3.micro`.
- **Não incluir:** Secrets Manager, Multi-AZ, Auto Scaling complexo.
- **Banco:** reaproveitar o RDS existente; não criar RDS novo em templates.

### Nomenclatura (prefixo `bia`)

| Recurso | Sem ALB | Com ALB |
|---|---|---|
| Cluster | `cluster-bia` | `cluster-bia-alb` |
| Task Definition | `task-def-bia` | `task-def-bia-alb` |
| Service | `service-bia` | `service-bia-alb` |
| SG do banco | `bia-db` | `bia-db` |
| SG das EC2 | `bia-web` | `bia-ec2` |
| SG do ALB | — | `bia-alb` |

### Security Groups

Descrição das **inbound rules** sempre no formato `acesso vindo de <nome-do-sg>`.

- **bia-db:** porta 5432, origens `bia-dev` e `bia-web` (sem ALB) ou `bia-ec2` (com ALB).
- **bia-ec2:** All TCP a partir de `bia-alb` (portas dinâmicas do ECS).
- **bia-alb:** portas 80/443 a partir de `0.0.0.0/0` — descrição `acesso público HTTP/HTTPS`.
- **bia-web** (inbound) e **bia-dev** (o que é) não estão definidos nas regras —
  **perguntar ao usuário** em vez de assumir.

Preferir sempre SG referenciando SG (menor privilégio).

## Pipeline

"Pipeline" neste projeto = **CodePipeline (orquestração) + CodeBuild (build)**.

1. **Source:** GitHub, disparo em push na branch principal
2. **Build:** `buildspec.yml` — build da imagem, push para ECR (tags `latest` e hash do commit),
   gera `imagedefinitions.json` (container `bia`)
3. **Deploy:** ECS, rolling update do service

Role do CodeBuild precisa de permissões de ECR (push/pull) e ECS.
O `buildspec.yml` não usa cache nem otimização de camadas — manter assim (ver regras de Dockerfile).
Rollback automático **não** está configurado; para rollback manual:
`./deploy-ecs.sh rollback -t <hash-do-commit>`.

Troubleshooting: logs do build no CloudWatch, permissões IAM, health check do ECS,
conectividade com o RDS (`/api/tarefas`).

## Outros arquivos relevantes

- `deploy-ecs.sh` — build + deploy manual para ECS (padrões: `cluster-bia`, `service-bia`, `task-def-bia`, `us-east-1`)
- `.kiro/` — configuração original do agente Kiro/Amazon Q (regras de origem deste arquivo)
- `AmazonQ.md` — contexto equivalente para o Amazon Q
