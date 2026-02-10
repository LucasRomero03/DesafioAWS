  # RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

  Data: 09/02/2026  
  Empresa: Abstergo Industries  
  Responsável: Lucas Romero

  ## Introdução
  Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Lucas Romero. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

  ## Descrição do Projeto
  O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos especificos. A seguir, serão descritas as etapas do projeto:

  Etapa 1: Infra
  - Amazon EC2
  - Com o foco de subistituir os servidores físicos por infraestrutura sob demanda na nuvem
  - A empresa mantinha servidores físicos próprios, com custos elevados de aquisição, manutenção e energia, além de baixa flexibilidade para ajuste de capacidade.
  Com a adoção do Amazon EC2, será possível substituir a infraestrutura on-premisse por instâncias sob demanda, eliminando custos fixos com hardware e pagando apenas pelos recursos que serão de fato utilizados.

  Etapa 2: Escalabilidade
  -  Amazon EC2 Auto Scaling
  - Com o foco de ajustar automaticamente a capacidade conforme a demanda
  - No ambiente atual on-premisse, os servidores precisam ser dimensionados para picos de uso, permanecendo ociosos na maior parte do tempo.Com o EC2 Auto Scaling, a infraestrutura passou a aumentar ou reduzir a quantidade de instâncias automaticamente, evitando desperdício de recursos e reduzindo custos operacionais em períodos de baixa demanda

  Etapa 3: Armazenamento
  - Amazon S3
  - Troca da infra on-premisse de armazenamento de dados para um na nuvem com uso de camadas de menor custo
  - No ambiente on-premisse, a empresa armazena arquivos e backups em servidores locais, exigindo investimento em discos, manutenção e expansão de storage.Com a migração para o Amazon S3, os dados passaram a ser armazenados na nuvem utilizando a classe S3 Standard para arquivos de uso frequente e a classe S3 Standard-IA (Infrequent Access) para arquivos acessados com menor frequência.



  ## Conclusão
  A implementação de ferramentas  on-premisse na empresa *Abstergo Industries* para o ambiente cloud, não só aumentarão a eficacia e a produtividade da empresa, como também impctara diretamente no custo demandando para suprir a infra. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

  ## Anexos

  Amazon EC2
https://docs.aws.amazon.com/ec2/

Amazon EC2 Auto Scaling
https://docs.aws.amazon.com/autoscaling/ec2/

Amazon S3 (Classes de Armazenamento)
https://docs.aws.amazon.com/s3/

https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html

  Assinatura do Responsável pelo Projeto:

  Lucas Romero E. Corrêa