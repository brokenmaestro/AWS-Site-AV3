# AWS - Site Estático na VPC | AV3

Entrega da AV3 de Cloud Computing

## Entrega

- [Relatório com prints e explicações curtas dos esperimentos 2, 3 e 4]
- [Respostas às questões de fixação]

## Arquitetura e experimentos

O laboratório utilizou um bucket S3 privado, duas instâncias EC2 com Apache em sub-redes privadas, um endpoint Gateway do S3, um NAT Gateway e um Application Load Balancer público. A infraestrutura foi definida em um template CloudFormation.

Foram executados quatro experimentos:

1. Balanceamento de requisições entre as duas instâncias.
2. Atualização do conteúdo no S3 e sincronização das instâncias em etapas.
3. Restrição e restauração da política do endpoint do S3, com observação de `AccessDenied`.
4. Parada e recuperação do Apache em uma instância, acompanhando health checks e failover.

## Estado final

A stack alcançou `DELETE_COMPLETE` em **26/11/2026 às 22:33:47 BRT**. Os dois buckets do site foram esvaziados e excluídos; as instâncias foram encerradas e a remoção dos recursos do laboratório foi conferida no Console.

**O site está offline após a limpeza.** Os endereços e identificadores no relatório documentam os testes realizados. O bucket de templates, a VPC padrão e as configurações IAM preparadas fora da stack foram preservados.

O Budget mensal `AV3-Site-VPC-US2`, de **US$ 2**, foi criado após a limpeza, com três alertas configurados e destinatário verificado. Não foi provocado um estouro do orçamento para testar o recebimento de um alerta de custo.

A fatura consultada em **27/11/2026 às 00:43:15 BRT** mostrava cerca de **US$ 1,51** nos grupos de uso observados, compensados por créditos, e **US$ 0,00 de total estimado**. O status era pendente e os dados eram parciais. A estimativa base separada de US$ 1,99 considera a duração da stack e não representa uma fatura final.


