# Relatório — Deploy automatizado com EC2 e RDS

Guilherme Brasil
Gabriel Rodrigues
Gabriel Gonçalves

Computação em Nuvem

---

## 1. Entregáveis

| Item | Onde |
|---|---|
| Repositório | https://github.com/guilherme-brasil-cst/projeto-final-nuvem |
| Aplicação | http://52.5.106.168:8000/ (porta 8000 liberada apenas para IPs autorizados) |
| Health check | http://52.5.106.168:8000/health → `{"status":"ok","database":"connected"}` |
| Pipeline (4 jobs verdes) | Aba **Actions** → *CI/CD - EC2 e RDS*, execuções #1 (push) e #2 (novo deploy manual) |
| Prints / evidências | Pasta [Prints/](Prints/README.md) |
| Validação das evidências | [VALIDACAO_E_EVIDENCIAS.md](VALIDACAO_E_EVIDENCIAS.md) |
| Roteiro da apresentação e encerramento | [APRESENTACAO.md](APRESENTACAO.md) |

O código-fonte e o workflow `.github/workflows/ci.yml` do template do professor não foram alterados. Foram acrescentados apenas documentação (este relatório, `VALIDACAO_E_EVIDENCIAS.md`, `APRESENTACAO.md` e os integrantes no início do `README.md`) e a pasta de prints.

## 2. Arquitetura

```text
GitHub (main) ── Actions: testes → build + PostgreSQL de CI → push ECR → deploy SSH
                                                    │                     │
                                     Amazon ECR (privado) ──► EC2 nuvem-app (Docker :8000)
                                                                          │  TLS 5432
                                                              RDS nuvem-db PostgreSQL 16 (privado)
```

EC2, RDS e ECR estão na mesma região (us-east-1) e na mesma VPC padrão.

## 3. Infraestrutura criada

| Recurso | Configuração |
|---|---|
| ECR | Repositório privado `projeto-final-nuvem`, tags mutáveis, scan on push |
| EC2 | `nuvem-app`, Ubuntu Server 24.04 LTS x86_64, t3.micro, gp3 8 GiB criptografado, IMDSv2 obrigatório, par de chaves `nuvem-app` (.pem), sub-rede pública us-east-1a, IP elástico 52.5.106.168 |
| Docker na EC2 | Instalado pelo *user data* com os mesmos comandos de `scripts/prepare-ec2.sh`; usuário `ubuntu` no grupo `docker` |
| RDS | `nuvem-db`, PostgreSQL 16.16, db.t3.micro, Single-AZ, gp3 20 GiB criptografado, usuário `postgres`, banco inicial `tarefas`, porta 5432, **sem acesso público** |
| Chave de deploy | Par ed25519 exclusivo do GitHub Actions; a pública está no `authorized_keys` do `ubuntu`, a privada só no secret `EC2_SSH_PRIVATE_KEY` |

### Grupos de segurança

A AWS não aceita nomes de grupo começando com `sg-`. Por isso os grupos foram criados com os nomes `nuvem-app` e `nuvem-db` e identificados no console pela tag Name `sg-nuvem-app` e `sg-nuvem-db`.

| Grupo | Entrada | Origem |
|---|---|---|
| sg-nuvem-app (EC2) | SSH TCP 22 | IP do aluno /32 |
| sg-nuvem-app (EC2) | TCP 8000 | IP do aluno /32 (incluir o IP do professor quando necessário) |
| sg-nuvem-app (EC2) | SSH TCP 22 temporário | IP do runner /32, criado e revogado pelo próprio pipeline |
| sg-nuvem-db (RDS) | PostgreSQL TCP 5432 | **somente** o grupo sg-nuvem-app |

Nenhuma porta foi aberta para `0.0.0.0/0`. A saída de ambos os grupos é a padrão.

## 4. GitHub — ambiente DES

**6 secrets:** `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `EC2_SSH_PRIVATE_KEY`, `EC2_SSH_KNOWN_HOSTS`, `DB_PASSWORD`.

**8 variables:** `AWS_REGION=us-east-1`, `ECR_REPOSITORY=projeto-final-nuvem`, `EC2_HOST=52.5.106.168`, `EC2_USER=ubuntu`, `EC2_SG_ID` (ID do sg-nuvem-app), `DB_HOST` (endpoint do RDS), `DB_NAME=tarefas`, `DB_USER=postgres`.

O `EC2_SSH_KNOWN_HOSTS` foi montado com a chave ed25519 do servidor lida pela API da AWS (*Get system log*, bloco SSH HOST KEY), e não por `ssh-keyscan`. A senha do banco foi gerada aleatoriamente e não aparece em nenhum arquivo ou print.

## 5. Pipeline

| Job | Resultado |
|---|---|
| 01 Qualidade e testes | Compilação, Pytest e relatório de cobertura |
| 02 Build e teste com PostgreSQL | Build da imagem, CRUD real e persistência após recriação, com PostgreSQL de CI |
| 03 Publicar imagem no Amazon ECR | Imagem testada publicada com tag igual ao SHA do commit |
| 04 Deploy na EC2 e conexão com RDS | Regra SSH /32 temporária, login no ECR via SSH, `docker run` com as variáveis do banco, health check e revogação da regra |

- **Execução #1** (push na `main`): quatro jobs verdes na primeira tentativa (1m49s).
- **Execução #2** (*Run workflow* na `main`, sem alterar o código): quatro jobs verdes (1m40s). Essa execução foi o novo deploy usado na prova de persistência.
- **Execução #7** (merge do PR #2): os jobs 01 e 02 passaram, mas o job 03 falhou com `The security token included in the request is invalid`, porque as credenciais temporárias do Learner Lab daquela sessão já tinham expirado. Não é erro de código nem de infraestrutura: basta atualizar os três secrets AWS do ambiente DES e reexecutar (ver seção 8). Os commits seguintes, apenas de documentação, usaram `[skip ci]` para não repetir a falha.

## 6. Validação e persistência

1. No navegador, `/health` retornou `{"status":"ok","database":"connected"}`, e a interface mostrou "Banco conectado".
2. Foi criada a tarefa **"Teste de persistência - Grupo 01"**. Na EC2, `docker ps` mostrou o container `0e726bbc2633`.
3. O workflow foi executado novamente em `main`. O deploy removeu o container anterior e criou o `dbf214ebda41`.
4. Após o novo deploy, a tarefa continuava em `/api/tasks` e na interface. Os dados ficam no RDS, fora da EC2 e do container.
5. Uma segunda tarefa fictícia foi criada, concluída, reaberta e excluída. O `docker logs` registra os `PATCH` e o `DELETE` (204).

Os comandos na EC2 (`docker ps`, `docker logs --tail`, `curl localhost:8000/health`) foram executados via AWS Systems Manager, sem `docker inspect` e sem expor variáveis do container.

## 7. Custos e encerramento

| Recurso | Preço de referência (us-east-1, on-demand) | 24 h × 30 dias |
|---|---|---|
| EC2 t3.micro | US$ 0,0104/h | ≈ US$ 7,59 |
| RDS db.t3.micro PostgreSQL | ≈ US$ 0,018/h | ≈ US$ 13,14 |
| RDS gp3 20 GiB | ≈ US$ 0,115/GiB-mês | ≈ US$ 2,30 |
| EBS gp3 8 GiB (EC2) | US$ 0,08/GiB-mês | ≈ US$ 0,64 |
| IPv4 público / IP elástico | US$ 0,005/h | ≈ US$ 3,65 |
| ECR (~50 MB) | US$ 0,10/GB-mês | < US$ 0,01 |
| **Total máximo** | | **≈ US$ 27/mês** |

O trabalho usa os créditos do AWS Academy Learner Lab. Após a avaliação e a autorização do professor, a desativação segue a etapa 12 do guia:
1. Terminar a EC2 `nuvem-app` e liberar o IP elástico.
2. Excluir o RDS `nuvem-db`, sem snapshot final, porque os dados são fictícios.
3. Excluir o repositório ECR `projeto-final-nuvem` e suas imagens.
4. Excluir os grupos `nuvem-db` e `nuvem-app` (nessa ordem) e o par de chaves `nuvem-app`.
5. Remover a chave de deploy do `authorized_keys` e os secrets do ambiente DES.

## 8. Dificuldades e decisões

- **Nome dos grupos de segurança:** a AWS rejeita nomes no formato `sg-*`. Foram usados `nuvem-app` e `nuvem-db`, com tag Name `sg-nuvem-app` e `sg-nuvem-db`.
- **IP fixo:** como o Learner Lab desliga as instâncias ao fim da sessão, foi associado um IP elástico. Assim `EC2_HOST` e `EC2_SSH_KNOWN_HOSTS` continuam válidos entre sessões.
- **Credenciais temporárias:** os três secrets AWS do Learner Lab expiram com a sessão. Antes de uma nova execução, eles devem ser atualizados em conjunto.
- **Template:** o repositório do professor não estava marcado como *template repository*. O conteúdo foi copiado sem alterações para um repositório próprio, com a branch `main`.

## 9. Integrantes e distribuição das tarefas

| Integrante | Responsabilidades |
|---|---|
| Guilherme Brasil | Infraestrutura AWS (ECR, EC2, RDS e Security Groups), ambiente DES, execução do pipeline, prova de persistência e prints |
| Gabriel Rodrigues | Validação das evidências contra o checklist e análise dos logs do pipeline (VALIDACAO_E_EVIDENCIAS.md); revisão do PR de apresentação |
| Gabriel Gonçalves | Roteiro da apresentação, checklist de encerramento e distribuição de tarefas (APRESENTACAO.md); revisão do PR de validação |
