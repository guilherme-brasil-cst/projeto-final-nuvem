# Apresentação e encerramento

## Roteiro (3 a 5 minutos)

1. Arquitetura (até 0:45): mostrar o fluxo GitHub Actions -> ECR -> EC2 -> RDS. O Actions testa a aplicação e a imagem com um PostgreSQL de CI, publica no ECR com a tag do commit e faz o deploy por SSH na EC2 `nuvem-app`. O container roda na porta 8000 e usa o banco do RDS `nuvem-db` por TLS.
2. Security groups e DES (até 1:25): mostrar nos [prints 02 e 03](Prints/README.md) que as portas 8000 e 22 da EC2 só aceitam IPs autorizados e que a 5432 do RDS só aceita o SG da EC2. Comentar que o pipeline abre a 22 para o IP do runner e fecha no final. Mostrar só os nomes dos 6 secrets e das 8 variables do DES.
3. Pipeline (até 2:00): abrir a [execução #1](https://github.com/guilherme-brasil-cst/projeto-final-nuvem/actions/runs/46446040605) e mostrar os quatro jobs verdes.
4. Aplicação (até 2:35): de um IP liberado, abrir `http://<IP-da-EC2>:8000/` e mostrar "Banco conectado", depois o `/health`. Se o Lab estiver desligado, usar o print 12.
5. Persistência (até 4:00): mostrar a tarefa "Teste de persistência - Grupo 01" e o `docker ps` com o container `0e726bbc2633`. Depois mostrar o novo deploy da [execução #2](https://github.com/guilherme-brasil-cst/projeto-final-nuvem/actions/runs/46447072855), o container novo `dbf214ebda41` e a tarefa ainda lá (prints 14 a 17).

## Checklist de encerramento (só depois da autorização do professor)

- [ ] Abrir o console pelo Learner Lab na região `us-east-1` e conferir os nomes dos recursos.
- [ ] Antes de terminar a EC2, tirar a chave de deploy do `~ubuntu/.ssh/authorized_keys`.
- [ ] Terminar a EC2 `nuvem-app` e liberar o IP elástico.
- [ ] Excluir o RDS `nuvem-db` sem snapshot final.
- [ ] Excluir o repositório ECR `projeto-final-nuvem` com as imagens.
- [ ] Excluir os security groups `nuvem-db` e depois `nuvem-app`.
- [ ] Excluir o par de chaves `nuvem-app`.
- [ ] Apagar os 6 secrets do ambiente DES no GitHub e as cópias locais da chave de deploy.
- [ ] Conferir se não sobrou nada cobrando (volumes, snapshots, IPs elásticos) e olhar o orçamento do Lab.
