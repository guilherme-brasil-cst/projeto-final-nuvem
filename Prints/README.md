# Prints do projeto final

Prints do console da AWS (us-east-1), do CloudShell, do GitHub e do navegador. O ID da conta e o IP pessoal foram ocultados e nenhum print mostra chave, senha ou token.

| Arquivo | O que mostra |
|---|---|
| [01-ec2-nuvem-app-em-execucao.png](01-ec2-nuvem-app-em-execucao.png) | EC2 `nuvem-app` (Ubuntu, t3.micro) rodando, 3/3 verificações de status, IP 52.5.106.168 |
| [02-sg-nuvem-app-regras-entrada.png](02-sg-nuvem-app-regras-entrada.png) | SG da EC2: só SSH 22 e TCP 8000, as duas restritas ao IP /32 do aluno. A regra temporária do pipeline já tinha sido removida |
| [03-sg-nuvem-db-5432-somente-sg-ec2.png](03-sg-nuvem-db-5432-somente-sg-ec2.png) | SG do banco: PostgreSQL 5432 aceito só a partir do SG da EC2 |
| [04-rds-nuvem-db-disponivel.png](04-rds-nuvem-db-disponivel.png) | RDS `nuvem-db` PostgreSQL, db.t3.micro, status Disponível |
| [05-rds-sem-acesso-publico-cli.png](05-rds-sem-acesso-publico-cli.png) | RDS com `AcessoPublico = False`, banco `tarefas`, porta 5432, criptografado, PostgreSQL 16.16 |
| [06-rds-regras-sg-entrada-da-ec2.png](06-rds-regras-sg-entrada-da-ec2.png) | Regras do RDS no console: entrada só pelo SG da EC2 |
| [07-ecr-imagem-publicada.png](07-ecr-imagem-publicada.png) | ECR `projeto-final-nuvem` com a imagem publicada pelo pipeline (tag = SHA do commit) |
| [08-github-des-6-secrets.png](08-github-des-6-secrets.png) | Ambiente DES com os 6 secrets (só os nomes) |
| [09-github-des-8-variables.png](09-github-des-8-variables.png) | Ambiente DES com as 8 variables |
| [10-github-actions-4-jobs-verdes-run1.png](10-github-actions-4-jobs-verdes-run1.png) | Execução #1: os quatro jobs verdes |
| [11-github-actions-runs-push-e-manual.png](11-github-actions-runs-push-e-manual.png) | Execuções #1 (push) e #2 (manual) com sucesso |
| [12-health-database-connected.png](12-health-database-connected.png) | `/health` no navegador: `{"status":"ok","database":"connected"}` |
| [13-app-docs-api.png](13-app-docs-api.png) | Documentação da API em `/docs` |
| [14-app-tarefa-criada-antes-do-novo-deploy.png](14-app-tarefa-criada-antes-do-novo-deploy.png) | Tarefa "Teste de persistência - Grupo 01" criada antes do novo deploy |
| [15-ec2-docker-ps-antes-do-novo-deploy.png](15-ec2-docker-ps-antes-do-novo-deploy.png) | Na EC2, antes: container `0e726bbc2633` e a tarefa no banco |
| [16-ec2-docker-ps-depois-do-novo-deploy.png](16-ec2-docker-ps-depois-do-novo-deploy.png) | Na EC2, depois da execução #2: container novo `dbf214ebda41` e a mesma tarefa |
| [17-app-tarefa-persistiu-apos-novo-deploy.png](17-app-tarefa-persistiu-apos-novo-deploy.png) | Navegador depois do novo deploy, com a tarefa ainda lá |
| [18-app-crud-concluir-tarefa-2.png](18-app-crud-concluir-tarefa-2.png) | Segunda tarefa concluída (botão vira "Reabrir") |
| [19-app-crud-tarefa-2-excluida.png](19-app-crud-tarefa-2-excluida.png) | Segunda tarefa reaberta e excluída, a de persistência continua |
| [20-ec2-docker-logs.png](20-ec2-docker-logs.png) | `docker logs --tail` do container: PATCH, DELETE 204 e health 200 |
