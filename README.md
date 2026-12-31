### **MediCloud**

#### Automação e repositório de laudos

v0.22.2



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
* Automação por evento (*s3:ObjectCreated:\** no diretório *laudos/* dispara *fn-processar-laudo*).
* Entrega de laudos: a Lambda atualiza o status para *DISPONIVEL* e envia um link para obtenção do laudo por e-mail via **Amazon SNS**.
* Dashboard no **Amazon CloudWatch** com métricas de invocações, erros e duração + alarme ligado ao SNS.
* Infraestrutura provisionada via **AWS CloudFormation**.
* Front-end SPA para testes do lado do funcionário (Criação de solicitações e envio de laudos) + Página isolada do paciente (Consulta de status e obtenção do laudo quando disponível).


> Nota de ambiente (Sandbox Vocareum): no laboratório acadêmico, o API Gateway e algumas ações do Budgets são restritas pela política da conta. Por isso, o MVP utiliza **Funções Lambdas** para contornar a restrição do **API Gateway** no ambiente sandbox, havendo menor latência e custo. Quanto ao controle do **AWS Budgets**, ele somente é entregue em ambientes de homologação reais da AWS. A configuração sugerida é de controle orçamentário limitando a US$ 5.00 por mês.



##### **Estrutura do Repositório**

* */infra* — Template do CloudFormation em YAML (Sem o Budgets, devido às limitações do Vocareum Lab).
* */docs* — Levantamento de requisitos funcionais e não funcionais (Documentação em análise de conformidade).
* */docs/prints* — Evidências de FinOps e demonstração de funcionamento (Em breve).



##### **Como Implantar**

1. Acesse o **AWS CloudFormation** na região desejada.
2. Faça upload do arquivo infra/medicloud-vocstack.yaml.
3. Informe o nome da pilha (medicloud-laudos) e um e-mail de notificação válido.
4. Confirme a inscrição no e-mail enviado pelo **Amazon SNS**.
5. Utilize as URLs exibidas na aba **Outputs** e o nome do bucket para testar e começar a utilizar.

Dica: Você pode poupar testes mais técnicos usando o link da chave "FrontendWebsiteUrl" em Outputs, após subir a stack.



##### **Notas da versão** - v0.22.1



* Separação de ambientes: ambiente dos funcionários permanece no SPA para criação de solicitações, consulta de registros e envio de laudos. Área do cliente isolada e separada do SPA para Consulta de status e obtenção do laudo mediante preenchimento de senha.
* Validação do tipo de arquivo: O envio de laudos agora passa por validação, aceitando somente arquivos PDF.
* O link dos laudos voltaram a ser temporários, com validade de 15 minutos após a validação da senha do paciente no ato da obtenção do laudo. Um novo link só é gerado se o cliente tentar obter o laudo após a expiração do último link temporário.

###### **— Correções de erros** 
* Não houveram correções nessa atualização.

