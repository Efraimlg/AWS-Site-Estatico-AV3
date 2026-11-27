# AWS - Site Estático na VPC | AV3

Trabalho acadêmico de Cloud Computing de Efraim, com execução em **26/11/2026** e fechamento da documentação e governança em **27/11/2026**, na região AWS **us-east-1**.

## Entrega

- [Relatório de execução e evidências - PDF, 51 páginas](Laboratorio_AWS/Relatorio_AV3.pdf)
- [Respostas - 31 questões e 2 reflexões, PDF, 10 páginas](Laboratorio_AWS/Respostas_AV3.pdf)
- [Pacote completo para download](Laboratorio_AWS_entrega.zip)
- [80 capturas originais e logs dos testes](Laboratorio_AWS/evidencias/)
- [Manifesto dos arquivos e hashes SHA256](Laboratorio_AWS/MANIFESTO_ENTREGA.json)

Também estão disponíveis as versões HTML do [relatório](Laboratorio_AWS/Relatorio_AV3.html) e das [respostas](Laboratorio_AWS/Respostas_AV3.html), para abrir localmente após baixar o projeto.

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

## Arquivos

| Pasta | Conteúdo |
|---|---|
| [`Laboratorio_AWS/site/`](Laboratorio_AWS/site/) | Arquivos originais do site |
| [`Laboratorio_AWS/experimentos/`](Laboratorio_AWS/experimentos/) | Versão 2 e materiais dos experimentos |
| [`Laboratorio_AWS/infra/`](Laboratorio_AWS/infra/) | Template e registros da infraestrutura |
| [`Laboratorio_AWS/politicas/`](Laboratorio_AWS/politicas/) | Políticas IAM usadas na preparação |
| [`Laboratorio_AWS/evidencias/`](Laboratorio_AWS/evidencias/) | Capturas numeradas de 01 a 80 e logs |
| [`Laboratorio_AWS/registro/`](Laboratorio_AWS/registro/) | Dados consolidados, custos e verificações |

O pacote publicado preserva os identificadores históricos da AWS e as evidências de faturamento do trabalho. Não contém arquivos de credenciais, chaves privadas ou tokens de autenticação.
