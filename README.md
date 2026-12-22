### **MediCloud**

#### Automação e repositório de laudos

v0.20.1



##### **Sobre o projeto**

Modernizamos o fluxo de solicitação de exames e entrega segura de laudos em PDF para clínicas médicas de médio porte, substituindo processos locais/manuais por uma arquitetura 100% serverless e orientada a eventos na AWS.



##### **Problema de negócio**

* **Ponto único de falha:** servidor local sujeito a quedas de energia/internet.
* **Ociosidade e custo fixo:** pico severo entre 7h e 11h, com infraestrutura ociosa à noite e fins de semana.
* **Gargalo operacional:** envio manual de PDFs por e-mail/WhatsApp.
* **Risco de privacidade (LGPD):** compartilhamento de laudos sem expiração ou controle de acesso.



##### **Arquitetura (MVP)**

* Requisições HTTPS via **AWS Lambda Function URLs**.
* Persistência no **Amazon DynamoDB** (On-Demand + PITR).
* Armazenamento de laudos PDF em bucket privado do **Amazon S3** com versionamento e lifecycle para o **Glacier Instant Retrieval** após 90 dias.
* Automação por evento (*s3:ObjectCreated:\** no diretório *laudos/* dispara *fn-processar-laudo*.
* Entrega de laudos: a Lambda atualiza o status para *DISPONIVEL*, gera uma **Pre-signed URL** válida por 15 minutos e envia por e-mail via **Amazon SNS**.
* Dashboard no **Amazon CloudWatch** com métricas de invocações, erros e duração + alarme ligado ao SNS.
* Infraestrutura provisionada via **AWS CloudFormation**.



> Nota de ambiente (Sandbox Vocareum): no laboratório acadêmico, as ações **apigateway:POST** e **budgets:ModifyBudget** são restritas pela política da conta. Por isso, o MVP utiliza **Lambda Function URLs** para contornar a restrição do **API Gateway** no ambiente sandbox, havendo menor latência e custo. O controle do **AWS Budgets** é entregue somente no arquivo YAML para produção, limitando a US$ 5.00 por mês.



##### **Estrutura do Repositório**

* */infra* — Templates do CloudFormation em YAML (Produção e Vocareum Lab)
* */src* — Funções Lambda em Python 3.12
* */docs* — Levantamento de requisitos (RF/RNF) e evidências.



##### **Como Implantar**

1. Acesse o **AWS CloudFormation** na região desejada.
2. Faça upload do arquivo infra/medicloud-prodstack.yaml.
3. Informe o nome da pilha (medicloud-laudos) e um e-mail de notificação válido.
4. Confirme a inscrição no e-mail enviado pelo **Amazon SNS**.
5. Utilize as URLs exibidas na aba **Outputs** e o nome do bucket para testar e começar a utilizar.



##### **Notas da versão** - v0.20.1



* Template *medicloud-vocstack.yaml* movido para o diretório */infra*
* Novo template *medicloud-prodstack.yaml* criado para produção sem as restrições do lab acadêmico (Vocareum Sandbox)
* Alarme do AWS Budgets configurado no template de produção (*medicloud-prodstack.yaml*). 

