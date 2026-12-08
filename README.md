# Projeto Final - Computação em Nuvem

Deploy automatizado de uma aplicação de lista de tarefas (FastAPI + PostgreSQL) na AWS, usando EC2, RDS e ECR, com pipeline no GitHub Actions.

Grupo:

- Guilherme Brasil
- Gabriel Rodrigues
- Gabriel Gonçalves

## Como funciona

A cada push na main, o GitHub Actions roda os testes, gera a imagem Docker, testa a imagem com um PostgreSQL temporário, envia para o ECR e faz o deploy na EC2 por SSH. Na EC2, o container sobe na porta 8000 e se conecta ao banco no RDS.

```text
GitHub Actions -> ECR -> EC2 (Docker, porta 8000) -> RDS PostgreSQL (privado)
```

O RDS não tem acesso público e só aceita conexão na porta 5432 vinda do security group da EC2. As portas 22 e 8000 da EC2 ficam liberadas só para IPs autorizados.

## Recursos na AWS (us-east-1)

- ECR: `projeto-final-nuvem`
- EC2: `nuvem-app` (Ubuntu 24.04, t3.micro)
- RDS: `nuvem-db` (PostgreSQL 16, db.t3.micro)
- Security groups: `sg-nuvem-app` e `sg-nuvem-db`

## Entrega

- [RELATORIO.md](RELATORIO.md): relatório do trabalho
- [Prints](Prints/README.md): prints das evidências
- [VALIDACAO_E_EVIDENCIAS.md](VALIDACAO_E_EVIDENCIAS.md): conferência das evidências e dos logs do pipeline
- [APRESENTACAO.md](APRESENTACAO.md): roteiro da apresentação e encerramento

## Rodar localmente

```bash
docker compose up --build -d
```

A aplicação fica em http://localhost:8000. Para parar: `docker compose down`.
