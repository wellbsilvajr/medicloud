### **MediCloud**

#### Automação e repositório de laudos

v0.10.1



##### **Informações importantes**

O projeto trata de uma proposta de arquitetura serverless na AWS para armazenagem segura e automação de envios de laudos.



##### **Descrição dos arquivos**

**medicloud-stack.yaml:** Parâmetros de configuração da arquitetura AWS por meio de IaC. Toda a infra deve ser montada através do envio deste arquivo como pilha no CloudFormation. Atualizações posteriores da infra devem ser feitas através do update da pilha com o envio da nova versão deste arquivo.




##### **Notas da versão** - v0.10.1



* Arquivo base medicloud-stack.yaml criado para acelerar a montagem da arquitetura em novas contas AWS via CloudFormation. O arquivo conta com as seguintes configurações:

  * Tabela *medicloud-exames* no DynamoDB On-Demand com PITR ativado;
  * Tópico *SNS* para notificações de status dos laudos e envio de laudos disponíveis via e-mail;
  * Funções Lambda em Python 3.12 para criar OS de exames (CriarSolicitacaoFunction), consultar status do laudo (ConsultarStatusFunction) e processar laudo + disparar o envio do laudo via SNS com link temporário do objeto no S3;
  * Permissão para o S3 invocar o Lambda;
  * Configuração de bucket privado no S3 com versionamento, lifecycle (90 dias para direcionar objetos ao Glacier IR) e gatilho;
  * Definição de permissões IAM do Lambda e S3.

