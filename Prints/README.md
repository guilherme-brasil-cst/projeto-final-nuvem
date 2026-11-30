# Prints — evidências do projeto final

Capturas feitas no Console da AWS (us-east-1), no AWS CloudShell, no GitHub e no navegador. ID da conta e IP pessoal foram ocultados; nenhum print mostra chaves, senhas ou tokens.

| Arquivo | O que comprova |
|---|---|
| [01-ec2-nuvem-app-em-execucao.png](01-ec2-nuvem-app-em-execucao.png) | EC2 `nuvem-app` (Ubuntu, t3.micro) em execução, 3/3 verificações de status, IP público 52.5.106.168 |
| [02-sg-nuvem-app-regras-entrada.png](02-sg-nuvem-app-regras-entrada.png) | SG da EC2 (`sg-nuvem-app`): somente SSH 22 e TCP 8000, ambos restritos ao IP /32 do aluno; a regra temporária do pipeline foi removida ao final |
| [03-sg-nuvem-db-5432-somente-sg-ec2.png](03-sg-nuvem-db-5432-somente-sg-ec2.png) | SG do banco (`sg-nuvem-db`): PostgreSQL 5432 aceito **apenas a partir do SG da EC2** |
| [04-rds-nuvem-db-disponivel.png](04-rds-nuvem-db-disponivel.png) | RDS `nuvem-db` PostgreSQL, db.t3.micro, status **Disponível**, gateway de acesso à internet desabilitado |
| [05-rds-sem-acesso-publico-cli.png](05-rds-sem-acesso-publico-cli.png) | RDS: `AcessoPublico = False`, banco `tarefas`, porta 5432, criptografado, Single-AZ, PostgreSQL 16.16 |
| [06-rds-regras-sg-entrada-da-ec2.png](06-rds-regras-sg-entrada-da-ec2.png) | Regras do RDS vistas no console: entrada somente pelo SG da EC2 |
| [07-ecr-imagem-publicada.png](07-ecr-imagem-publicada.png) | ECR privado `projeto-final-nuvem` com a imagem publicada pela pipeline (tag = SHA do commit) |
| [08-github-des-6-secrets.png](08-github-des-6-secrets.png) | Ambiente DES com os 6 secrets (somente nomes) |
| [09-github-des-8-variables.png](09-github-des-8-variables.png) | Ambiente DES com as 8 variables |
| [10-github-actions-4-jobs-verdes-run1.png](10-github-actions-4-jobs-verdes-run1.png) | Execução #1 (push na main): os quatro jobs verdes |
| [11-github-actions-runs-push-e-manual.png](11-github-actions-runs-push-e-manual.png) | Execuções #1 (push) e #2 (manual, novo deploy) concluídas com sucesso |
| [12-health-database-connected.png](12-health-database-connected.png) | `GET /health` no navegador: `{"status":"ok","database":"connected"}` |
| [13-app-docs-api.png](13-app-docs-api.png) | Documentação interativa da API em `/docs` |
| [14-app-tarefa-criada-antes-do-novo-deploy.png](14-app-tarefa-criada-antes-do-novo-deploy.png) | Tarefa "Teste de persistência - Grupo 01" criada antes do novo deploy |
| [15-ec2-docker-ps-antes-do-novo-deploy.png](15-ec2-docker-ps-antes-do-novo-deploy.png) | Na EC2, antes: container `0e726bbc2633`, health conectado, tarefa no banco |
| [16-ec2-docker-ps-depois-do-novo-deploy.png](16-ec2-docker-ps-depois-do-novo-deploy.png) | Na EC2, depois da execução #2: **novo** container `dbf214ebda41`, mesma tarefa no banco |
| [17-app-tarefa-persistiu-apos-novo-deploy.png](17-app-tarefa-persistiu-apos-novo-deploy.png) | Navegador atualizado após o novo deploy: a tarefa continua lá |
| [18-app-crud-concluir-tarefa-2.png](18-app-crud-concluir-tarefa-2.png) | Segunda tarefa fictícia concluída (botão passa a "Reabrir") |
| [19-app-crud-tarefa-2-excluida.png](19-app-crud-tarefa-2-excluida.png) | Segunda tarefa reaberta e excluída; a tarefa de persistência permanece |
| [20-ec2-docker-logs.png](20-ec2-docker-logs.png) | `docker logs --tail` do container: PATCH (concluir/reabrir), DELETE 204 e health 200 |
