# Validação das evidências e análise do pipeline

Conferência realizada sobre o guia em README.md, o [RELATORIO.md](RELATORIO.md), o [índice de evidências](Prints/README.md), os 20 prints e os logs completos das execuções #1 e #2 de 30/11/2026. Os resultados abaixo registram essas evidências históricas; não representam uma nova execução nem uma consulta atual à infraestrutura AWS.

## Checklist de entrega x evidência

| Item do checklist do guia | Evidência e resultado da conferência |
| --- | --- |
| Repositório a partir do template + DES | O relatório informa que o conteúdo do template foi copiado para este repositório, pois a origem não estava marcada como template. Portanto, a criação nativa por “Use this template” não está demonstrada. O ambiente DES está evidenciado com seis secrets, apenas nomes, em [08](Prints/08-github-des-6-secrets.png) e oito variables em [09](Prints/09-github-des-8-variables.png). |
| EC2 Ubuntu com Docker | [01](Prints/01-ec2-nuvem-app-em-execucao.png) mostra a EC2 em execução; [15](Prints/15-ec2-docker-ps-antes-do-novo-deploy.png) e [16](Prints/16-ec2-docker-ps-depois-do-novo-deploy.png) mostram Docker e a aplicação. Ubuntu 24.04 LTS e a instalação do Docker são descritos no relatório; o print 01 isoladamente não comprova a distribuição. |
| RDS PostgreSQL privado | [04](Prints/04-rds-nuvem-db-disponivel.png) mostra o RDS disponível; [05](Prints/05-rds-sem-acesso-publico-cli.png) confirma PostgreSQL 16.16, porta 5432, armazenamento criptografado e AcessoPublico=False. |
| SG do RDS: 5432 somente a partir do SG da EC2; 8000 restrita | [03](Prints/03-sg-nuvem-db-5432-somente-sg-ec2.png) e [06](Prints/06-rds-regras-sg-entrada-da-ec2.png) mostram a origem da entrada 5432 como o SG da EC2. [02](Prints/02-sg-nuvem-app-regras-entrada.png) mostra 22 e 8000 restritas ao IPv4/32 do usuário. A saída 0.0.0.0/0 do print 06 não é uma regra de entrada pública no banco. |
| Imagem no ECR e quatro jobs verdes | [07](Prints/07-ecr-imagem-publicada.png) mostra a imagem publicada com a tag do commit. [10](Prints/10-github-actions-4-jobs-verdes-run1.png) mostra os quatro jobs verdes da execução #1; [11](Prints/11-github-actions-runs-push-e-manual.png) mostra as duas execuções concluídas com sucesso. Os oito logs foram conferidos individualmente. |
| /health conectado e persistência após novo deploy | [12](Prints/12-health-database-connected.png) mostra status ok e database connected. [14](Prints/14-app-tarefa-criada-antes-do-novo-deploy.png), [15](Prints/15-ec2-docker-ps-antes-do-novo-deploy.png), [16](Prints/16-ec2-docker-ps-depois-do-novo-deploy.png) e [17](Prints/17-app-tarefa-persistiu-apos-novo-deploy.png) mostram a mesma tarefa após a troca do container. [13](Prints/13-app-docs-api.png) documenta a API; [18](Prints/18-app-crud-concluir-tarefa-2.png), [19](Prints/19-app-crud-tarefa-2-excluida.png) e [20](Prints/20-ec2-docker-logs.png) complementam a validação de CRUD. |
| Relatório sem credenciais | A leitura de RELATORIO.md e dos 20 prints não identificou valores de chaves, senhas ou tokens. [08](Prints/08-github-des-6-secrets.png) exibe somente nomes de secrets; [09](Prints/09-github-des-8-variables.png) contém configuração sem senha; [20](Prints/20-ec2-docker-logs.png) apresenta requisições com o IP do usuário ocultado. O índice Prints/README.md descreve as ocultações. |

## Análise dos logs do pipeline

A [execução #1](https://github.com/guilherme-brasil-cst/projeto-final-nuvem/actions/runs/46446040605) foi disparada por push na main e terminou com sucesso em 1min49s. A [execução #2](https://github.com/guilherme-brasil-cst/projeto-final-nuvem/actions/runs/46447072855) foi uma execução manual histórica na main e terminou com sucesso em 1min40s. Ambas usaram o commit `792efd61ae5494ea2d8205b6372a4797f861fe7c`. Nenhum workflow foi disparado manualmente nesta conferência.

### 1. Qualidade e testes

Nas duas execuções, o job preparou Python 3.13, instalou dependências, verificou a sintaxe com compileall e executou pytest com cobertura e relatório JUnit.

| Dado | Execução #1 | Execução #2 |
| --- | --- | --- |
| Testes | 12 aprovados em 0,70s | 12 aprovados em 0,63s |
| Cobertura total | 70%: 81 instruções, 24 não cobertas | 70%: 81 instruções, 24 não cobertas |
| Cobertura por arquivo | app/db.py: 30%; app/main.py: 91%; app/__init__.py: 100% | Mesmos percentuais |
| Avisos | 1 aviso de depreciação do TestClient/Starlette | Mesmo aviso; sem falha |
| Relatórios | coverage.xml e reports/junit.xml enviados como relatorios-de-teste | Mesmos relatórios enviados |

Os logs registram retenção de sete dias para os relatórios; isso não assegura que os artefatos continuem disponíveis depois desse prazo.

### 2. Build e teste com PostgreSQL

Nas duas execuções, o job construiu a imagem Docker, iniciou o ambiente de CI com PostgreSQL, aguardou o banco saudável e executou scripts/smoke_test.py. O resultado foi **“CRUD e persistencia confirmados no PostgreSQL de CI”**: às 15:05:22 UTC na #1 e 15:10:29 UTC na #2. Portanto, o smoke test passou em ambas. Esse teste usa PostgreSQL de CI; a conexão com RDS é validada no deploy.

A imagem testada foi exportada para imagem.tar.gz e enviada no artefato imagem-testada, com retenção de um dia. O Compose de CI foi encerrado com remoção de seus volumes de teste; essa limpeza não é do RDS.

### 3. Publicar imagem no Amazon ECR

Nas duas execuções, o job baixou o artefato imagem-testada, configurou as credenciais AWS mascaradas, autenticou no ECR, carregou a imagem testada, aplicou a tag e publicou no repositório projeto-final-nuvem. O logout do ECR ocorreu ao final.

A tag publicada em ambas foi **792efd61ae5494ea2d8205b6372a4797f861fe7c**, correspondente ao SHA completo do commit. Os digests confirmados pelo push foram:

- #1: sha256:bb2b29b10f0b1d57ff94e4ebafcf8254549ce2b0a6f4eaaef73c3050507bfff9.
- #2: sha256:712a327f3789b87cfd45003fd454ea0b5be1b8f97ca0699aac6da106a0a9bad0.

A mesma tag aponta para builds com digests diferentes após a reexecução; o print 07 registra a imagem da segunda execução. O nome da tag, sozinho, não identifica imutavelmente o conteúdo das duas imagens.

### 4. Deploy na EC2 e conexao com RDS

Os dois jobs carregaram a configuração de DES, prepararam a chave e a verificação do host SSH, liberaram temporariamente TCP 22 somente para o IP /32 do runner, testaram SSH e Docker, autenticaram o Docker da EC2 no ECR e implantaram a imagem com a configuração do RDS. Ao final, limparam a autenticação no ECR e revogaram a entrada SSH temporária.

| Dado | Execução #1 | Execução #2 |
| --- | --- | --- |
| Regra temporária criada | sgr-0f4633b734d3795c8, TCP 22, runner 20.112.239.47/32, às 15:05:53 UTC | sgr-0be6cb49fa79c2ee8, TCP 22, runner 20.168.127.79/32, às 15:11:05 UTC |
| Descrição da regra | github-actions-46446040605 | github-actions-46447072855 |
| Health check | status=ok, database=connected, às 15:06:06 UTC | status=ok, database=connected, às 15:11:15 UTC |
| Confirmação do deploy | “Aplicacao implantada e banco conectado” | Mesma confirmação |
| Revogação SSH | revoke-security-group-ingress retornou Return=true e o mesmo ID de regra, às 15:06:08 UTC | Retornou Return=true e o mesmo ID de regra, às 15:11:17 UTC |

A persistência no RDS é corroborada pelos prints 15 e 16: o container mudou de 0e726bbc2633 para dbf214ebda41, enquanto a tarefa de ID 1, “Teste de persistência - Grupo 01”, permaneceu com done=false. Os prints 14 e 17 mostram a tarefa na interface antes e depois. Isso complementa o health check, que por si só comprova conexão, não a preservação da tarefa.

## Conferência de segurança

Nos materiais examinados — README.md, RELATORIO.md, Prints/README.md, as 20 imagens e os logs dos oito jobs — não foram identificadas chaves privadas, senhas ou tokens em claro. Os nomes dos secrets estão visíveis no print 08, mas seus valores não; os logs mascaram valores sensíveis com ***. Identificadores de recursos, endpoint do RDS e IP público da EC2 são configuração, não credenciais de autenticação. Esta conclusão se limita aos materiais lidos, sem afirmar auditoria de todo o histórico Git ou do estado atual da conta AWS.

A regra SSH temporária foi **removida ao final de cada uma das duas execuções**, conforme a resposta Return=true da AWS e os IDs revogados descritos acima. As evidências de SG mostram 8000 restrita a /32 e 5432 com origem no SG da EC2, sem entrada pública no RDS. A aplicação didática não possui autenticação; a restrição de rede registrada no guia continua relevante.
