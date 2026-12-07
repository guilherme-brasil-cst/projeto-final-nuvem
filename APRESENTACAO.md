# Apresentação e encerramento

## Roteiro da apresentação (3 a 5 minutos)

1. **0:00–0:45 · Arquitetura.** Apresente o fluxo **GitHub Actions → ECR → EC2 → RDS**. O Actions testa a aplicação FastAPI e a imagem Docker com PostgreSQL de CI, publica a imagem aprovada no ECR privado com a tag do commit e faz o deploy por SSH na EC2 `nuvem-app`. O container atende na porta 8000 e usa o PostgreSQL privado do RDS `nuvem-db` por TLS.
2. **0:45–1:25 · Security Groups e DES.** Mostre nos [prints 02 e 03](Prints/README.md) que TCP 8000 e SSH 22 na EC2 têm origens restritas. Durante o deploy, o pipeline libera temporariamente SSH para o IP /32 do runner e revoga a regra ao final. A entrada 5432 no RDS aceita somente o Security Group da EC2. Apresente apenas os nomes da configuração de `DES`:

   - **6 secrets** — `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `EC2_SSH_PRIVATE_KEY`, `EC2_SSH_KNOWN_HOSTS`, `DB_PASSWORD`.
   - **8 variables** — `AWS_REGION`, `ECR_REPOSITORY`, `EC2_HOST`, `EC2_USER`, `EC2_SG_ID`, `DB_HOST`, `DB_NAME`, `DB_USER`.

3. **1:25–2:00 · Pipeline.** Abra a [execução #1 no GitHub Actions](https://github.com/guilherme-brasil-cst/projeto-final-nuvem/actions/runs/46446040605) e mostre os quatro jobs verdes em ordem: Qualidade e testes, Build e teste com PostgreSQL, Publicar imagem no Amazon ECR e Deploy na EC2 e conexão com RDS.
4. **2:00–2:35 · Aplicação.** De um IP autorizado, abra a lista de tarefas no navegador em `http://<IP-da-EC2>:8000/` e mostre o indicador “Banco conectado”. Abra `/health` e destaque a resposta `{"status":"ok","database":"connected"}`. Use o print 12 se o ambiente estiver indisponível.
5. **2:35–4:00 · Persistência.** Mostre a criação da tarefa “Teste de persistência - Grupo 01” e o `docker ps` com o container `0e726bbc2633`. Passe para o novo deploy já registrado na [execução #2](https://github.com/guilherme-brasil-cst/projeto-final-nuvem/actions/runs/46447072855). Compare com o `docker ps` posterior, que mostra `dbf214ebda41`, e com a tela atualizada, que mantém a mesma tarefa. Os [prints 14 a 17](Prints/README.md) registram a sequência. A troca do container com a manutenção da tarefa demonstra a persistência no RDS.

## Checklist de encerramento (após autorização do professor)

- [ ] **Preparar o encerramento.** Abra o console pelo Learner Lab, selecione a região do projeto (`us-east-1`) e confirme os nomes dos recursos. Antes de terminar a EC2, use a sessão administrativa no AWS Systems Manager para retirar de `~ubuntu/.ssh/authorized_keys` apenas a chave pública dedicada ao deploy do GitHub Actions.
- [ ] **Terminar a EC2 e liberar o IP elástico.** Em **EC2 → Instances**, selecione `nuvem-app` e use **Instance state → Terminate instance**. Aguarde o estado **Terminated**. Em **EC2 → Elastic IP addresses**, selecione o IP elástico do projeto, desassocie-o se ainda estiver associado e use **Actions → Release Elastic IP addresses**.
- [ ] **Excluir o RDS.** Em **RDS → Databases**, selecione `nuvem-db`. Se houver proteção contra exclusão, desabilite-a em **Modify**. Use **Actions → Delete**, desmarque **Create final snapshot**, confirme a exclusão dos dados fictícios e aguarde o banco desaparecer da lista.
- [ ] **Excluir o ECR e suas imagens.** Em **Amazon ECR → Private registry → Repositories**, selecione `projeto-final-nuvem`, escolha **Delete** e confirme a exclusão do repositório com todas as imagens.
- [ ] **Excluir os Security Groups.** Em **EC2 → Security Groups**, exclua primeiro `nuvem-db` e depois `nuvem-app` em **Actions → Delete security groups**. Se houver dependência, aguarde a remoção das interfaces da EC2 e do RDS e confira as associações antes de tentar de novo.
- [ ] **Excluir o par de chaves.** Em **EC2 → Key Pairs**, selecione `nuvem-app` e use **Actions → Delete**. Esse é o par da instância. A chave dedicada ao deploy é removida separadamente.
- [ ] **Remover credenciais do deploy.** No GitHub, abra **Settings → Environments → DES** e exclua os seis secrets listados acima, incluindo `EC2_SSH_PRIVATE_KEY`. Elimine as cópias locais da chave dedicada ao deploy.
- [ ] **Confirmar o fim das cobranças.** Confira no console se sobraram recursos do projeto, especialmente volumes EBS, backups ou snapshots do RDS, IPs elásticos e imagens no ECR. Revise o painel de orçamento do Learner Lab e confirme que nenhum recurso do projeto continua gerando cobrança.
