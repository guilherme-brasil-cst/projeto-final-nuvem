# Relatório - Deploy automatizado com EC2 e RDS

Guilherme Brasil
Gabriel Rodrigues
Gabriel Gonçalves

Computação em Nuvem

---

## 1. Entregáveis

| Item | Onde |
|---|---|
| Repositório | https://github.com/guilherme-brasil-cst/projeto-final-nuvem |
| Aplicação | http://52.5.106.168:8000/ (porta 8000 liberada só para IPs autorizados) |
| Health check | http://52.5.106.168:8000/health, retorno `{"status":"ok","database":"connected"}` |
| Pipeline | Aba Actions, workflow "CI/CD - EC2 e RDS", execuções #1 (push) e #2 (novo deploy manual) |
| Prints | Pasta [Prints](Prints/README.md) |
| Validação das evidências | [VALIDACAO_E_EVIDENCIAS.md](VALIDACAO_E_EVIDENCIAS.md) |
| Roteiro da apresentação e encerramento | [APRESENTACAO.md](APRESENTACAO.md) |

O código da aplicação e o workflow `.github/workflows/ci.yml` do template do professor não foram alterados. O README do template foi trocado por um resumo do projeto, e foram acrescentados este relatório, os outros dois documentos e a pasta de prints.

## 2. Arquitetura

```text
GitHub (main) -> Actions: testes -> build + PostgreSQL de CI -> push ECR -> deploy SSH

ECR (privado) -> EC2 nuvem-app (Docker, porta 8000) -> RDS nuvem-db PostgreSQL 16 (privado, TLS na 5432)
```

EC2, RDS e ECR estão na mesma região (us-east-1) e na VPC padrão.

## 3. Infraestrutura criada

| Recurso | Configuração |
|---|---|
| ECR | Repositório privado `projeto-final-nuvem`, tags mutáveis, scan on push |
| EC2 | `nuvem-app`, Ubuntu Server 24.04 LTS, t3.micro, disco gp3 de 8 GiB criptografado, IMDSv2, par de chaves `nuvem-app`, sub-rede pública us-east-1a, IP elástico 52.5.106.168 |
| Docker na EC2 | Instalado pelo user data com os mesmos comandos de `scripts/prepare-ec2.sh`, usuário `ubuntu` no grupo `docker` |
| RDS | `nuvem-db`, PostgreSQL 16.16, db.t3.micro, Single-AZ, gp3 de 20 GiB criptografado, usuário `postgres`, banco `tarefas`, porta 5432, sem acesso público |
| Chave de deploy | Par ed25519 só para o GitHub Actions. A pública está no `authorized_keys` do `ubuntu` e a privada só no secret `EC2_SSH_PRIVATE_KEY` |

### Security groups

A AWS não deixa criar grupo com nome começando por `sg-`. Por isso os grupos se chamam `nuvem-app` e `nuvem-db`, com a tag Name `sg-nuvem-app` e `sg-nuvem-db`.

| Grupo | Entrada | Origem |
|---|---|---|
| sg-nuvem-app (EC2) | SSH TCP 22 | IP do aluno /32 |
| sg-nuvem-app (EC2) | TCP 8000 | IP do aluno /32 (e do professor quando precisar) |
| sg-nuvem-app (EC2) | SSH TCP 22 temporário | IP do runner /32, criado e removido pelo pipeline |
| sg-nuvem-db (RDS) | PostgreSQL TCP 5432 | Somente o grupo sg-nuvem-app |

Nenhuma porta foi aberta para `0.0.0.0/0`. A saída dos dois grupos ficou a padrão.

## 4. GitHub: ambiente DES

6 secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `EC2_SSH_PRIVATE_KEY`, `EC2_SSH_KNOWN_HOSTS`, `DB_PASSWORD`.

8 variables: `AWS_REGION=us-east-1`, `ECR_REPOSITORY=projeto-final-nuvem`, `EC2_HOST=52.5.106.168`, `EC2_USER=ubuntu`, `EC2_SG_ID` (ID do sg-nuvem-app), `DB_HOST` (endpoint do RDS), `DB_NAME=tarefas`, `DB_USER=postgres`.

O `EC2_SSH_KNOWN_HOSTS` foi montado com a chave ed25519 do servidor que aparece no system log da instância (Get system log), sem usar `ssh-keyscan`. A senha do banco foi gerada aleatoriamente e não aparece em nenhum arquivo ou print.

## 5. Pipeline

| Job | O que faz |
|---|---|
| 01 Qualidade e testes | Compilação, Pytest e relatório de cobertura |
| 02 Build e teste com PostgreSQL | Build da imagem e teste de CRUD e persistência com o PostgreSQL de CI |
| 03 Publicar imagem no Amazon ECR | Publica a imagem testada com a tag igual ao SHA do commit |
| 04 Deploy na EC2 e conexão com RDS | Abre a regra SSH temporária, faz login no ECR, sobe o container com as variáveis do banco, testa o health check e remove a regra |

- Execução #1 (push na main): os quatro jobs passaram de primeira (1m49s).
- Execução #2 (Run workflow na main, sem mudar código): os quatro jobs passaram (1m40s). Foi o novo deploy usado no teste de persistência.
- Execução #7 (merge do PR #2): os jobs 01 e 02 passaram, mas o 03 falhou com `The security token included in the request is invalid`, porque as credenciais temporárias do Learner Lab daquela sessão já tinham expirado. Não foi erro de código nem de infraestrutura, basta atualizar os três secrets AWS do DES e rodar de novo (ver seção 8). Os commits seguintes, só de documentação, usaram `[skip ci]` para não repetir a falha.

## 6. Validação e persistência

1. No navegador, `/health` retornou `{"status":"ok","database":"connected"}` e a interface mostrou "Banco conectado".
2. Criamos a tarefa "Teste de persistência - Grupo 01". Na EC2, o `docker ps` mostrou o container `0e726bbc2633`.
3. Rodamos o workflow de novo na main. O deploy removeu o container anterior e criou o `dbf214ebda41`.
4. Depois do novo deploy a tarefa continuava em `/api/tasks` e na interface, já que os dados ficam no RDS e não no container.
5. Uma segunda tarefa de teste foi criada, concluída, reaberta e excluída. O `docker logs` mostra os `PATCH` e o `DELETE` (204).

Os comandos na EC2 (`docker ps`, `docker logs --tail` e `curl localhost:8000/health`) foram rodados pelo AWS Systems Manager. Não usamos `docker inspect` para não expor as variáveis do container.

## 7. Custos e encerramento

| Recurso | Preço de referência (us-east-1) | 24 h x 30 dias |
|---|---|---|
| EC2 t3.micro | US$ 0,0104/h | US$ 7,59 |
| RDS db.t3.micro PostgreSQL | US$ 0,018/h | US$ 13,14 |
| RDS gp3 20 GiB | US$ 0,115/GiB-mês | US$ 2,30 |
| EBS gp3 8 GiB (EC2) | US$ 0,08/GiB-mês | US$ 0,64 |
| IPv4 público / IP elástico | US$ 0,005/h | US$ 3,65 |
| ECR (cerca de 50 MB) | US$ 0,10/GB-mês | menos de US$ 0,01 |
| Total máximo | | cerca de US$ 27/mês |

O trabalho usa os créditos do Learner Lab. Depois da avaliação e com autorização do professor, o encerramento segue a etapa 12 do guia:

1. Terminar a EC2 `nuvem-app` e liberar o IP elástico.
2. Excluir o RDS `nuvem-db` sem snapshot final, já que os dados são de teste.
3. Excluir o repositório ECR `projeto-final-nuvem` e as imagens.
4. Excluir os grupos `nuvem-db` e `nuvem-app` (nessa ordem) e o par de chaves `nuvem-app`.
5. Tirar a chave de deploy do `authorized_keys` e apagar os secrets do DES.

## 8. Dificuldades e decisões

- Nome dos security groups: a AWS não aceita nome no formato `sg-*`, então usamos `nuvem-app` e `nuvem-db` com a tag Name `sg-nuvem-app` e `sg-nuvem-db`.
- IP fixo: o Learner Lab desliga as instâncias no fim da sessão, então associamos um IP elástico. Assim o `EC2_HOST` e o `EC2_SSH_KNOWN_HOSTS` continuam valendo entre sessões.
- Credenciais temporárias: os três secrets AWS do Learner Lab expiram junto com a sessão e precisam ser atualizados juntos antes de rodar o pipeline de novo.
- Template: o repositório do professor não estava marcado como template repository, então copiamos o conteúdo para um repositório nosso, com a branch `main`.

## 9. Integrantes e divisão das tarefas

| Integrante | Responsabilidades |
|---|---|
| Guilherme Brasil | Infraestrutura AWS (ECR, EC2, RDS e security groups), ambiente DES, execução do pipeline, teste de persistência e prints |
| Gabriel Rodrigues | Conferência das evidências com o checklist e análise dos logs do pipeline (VALIDACAO_E_EVIDENCIAS.md), revisão do PR da apresentação |
| Gabriel Gonçalves | Roteiro da apresentação, checklist de encerramento e divisão das tarefas (APRESENTACAO.md), revisão do PR de validação |
