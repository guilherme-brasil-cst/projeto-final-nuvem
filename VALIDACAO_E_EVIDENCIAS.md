# Validação das evidências e análise do pipeline

Conferimos o [relatório](RELATORIO.md), os [prints](Prints/README.md) e os logs das execuções #1 e #2 do dia 30/11/2026 contra o checklist de entrega do guia.

## Checklist x evidências

| Item do checklist | Evidência |
|---|---|
| Repositório + ambiente DES | O conteúdo do template foi copiado para este repositório porque o original não estava marcado como template. O DES aparece com os 6 secrets (só nomes) no [print 08](Prints/08-github-des-6-secrets.png) e as 8 variables no [print 09](Prints/09-github-des-8-variables.png). |
| EC2 Ubuntu com Docker | [01](Prints/01-ec2-nuvem-app-em-execucao.png) mostra a EC2 rodando. [15](Prints/15-ec2-docker-ps-antes-do-novo-deploy.png) e [16](Prints/16-ec2-docker-ps-depois-do-novo-deploy.png) mostram o Docker com a aplicação. |
| RDS PostgreSQL privado | [04](Prints/04-rds-nuvem-db-disponivel.png) mostra o RDS disponível e [05](Prints/05-rds-sem-acesso-publico-cli.png) mostra PostgreSQL 16.16, porta 5432, criptografia e AcessoPublico=False. |
| 5432 só a partir do SG da EC2, 8000 restrita | [03](Prints/03-sg-nuvem-db-5432-somente-sg-ec2.png) e [06](Prints/06-rds-regras-sg-entrada-da-ec2.png) mostram a entrada 5432 com origem no SG da EC2. [02](Prints/02-sg-nuvem-app-regras-entrada.png) mostra 22 e 8000 liberadas só para um IP /32. |
| Imagem no ECR e 4 jobs verdes | [07](Prints/07-ecr-imagem-publicada.png) mostra a imagem com a tag do commit. [10](Prints/10-github-actions-4-jobs-verdes-run1.png) mostra os 4 jobs verdes e [11](Prints/11-github-actions-runs-push-e-manual.png) as duas execuções com sucesso. |
| /health conectado e persistência | [12](Prints/12-health-database-connected.png) mostra o health ok. [14](Prints/14-app-tarefa-criada-antes-do-novo-deploy.png) a [17](Prints/17-app-tarefa-persistiu-apos-novo-deploy.png) mostram a mesma tarefa antes e depois da troca de container. [18](Prints/18-app-crud-concluir-tarefa-2.png) a [20](Prints/20-ec2-docker-logs.png) completam o teste do CRUD. |
| Sem credenciais expostas | Nenhum print ou arquivo mostra chave, senha ou token. O print 08 mostra só os nomes dos secrets e o IP pessoal foi ocultado nos prints. |

## Análise dos logs

As duas execuções usaram o commit `792efd6`. A #1 foi pelo push na main (1m49s) e a #2 foi manual (1m40s).

### 1. Qualidade e testes

Python 3.13, verificação de sintaxe com compileall e pytest com cobertura.

| | Execução #1 | Execução #2 |
|---|---|---|
| Testes | 12 aprovados | 12 aprovados |
| Cobertura | 70% | 70% |
| Avisos | 1 aviso de depreciação do TestClient | o mesmo |

### 2. Build e teste com PostgreSQL

O job gerou a imagem Docker, subiu o PostgreSQL de CI e rodou o `scripts/smoke_test.py`. Nas duas execuções o log terminou com "CRUD e persistencia confirmados no PostgreSQL de CI". A imagem testada foi passada para o próximo job como artefato.

### 3. Publicar imagem no ECR

O job carregou a imagem testada, fez login no ECR com as credenciais do DES (mascaradas no log) e publicou a imagem com a tag igual ao SHA completo do commit. Como a #2 usou o mesmo commit, a tag foi sobrescrita com a imagem nova. Por isso o ECR ficou com tag mutável.

### 4. Deploy na EC2 e conexão com RDS

O job liberou a porta 22 só para o IP do runner, testou SSH e Docker, fez login no ECR pela EC2, subiu o container com os dados do RDS e no final removeu a regra temporária.

| | Execução #1 | Execução #2 |
|---|---|---|
| Regra SSH temporária | criada para o IP do runner /32 | criada para o IP do runner /32 |
| Health check | status=ok, database=connected | status=ok, database=connected |
| Remoção da regra | Return=true | Return=true |

A persistência aparece nos prints 15 e 16: o container mudou de `0e726bbc2633` para `dbf214ebda41` e a tarefa "Teste de persistência - Grupo 01" continuou no banco.

## Segurança

Os logs mascaram os valores sensíveis com `***` e nenhum arquivo do repositório tem chave, senha ou token. A regra SSH temporária foi removida no fim das duas execuções. A 8000 está restrita a um IP /32 e a 5432 só aceita o SG da EC2, então o RDS não tem entrada pública.
