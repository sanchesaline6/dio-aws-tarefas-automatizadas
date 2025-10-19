# dio-aws-tarefas-automatizadas
Este laboratório tem como objetivo de consolidar seus conhecimentos em tarefas automatizadas com Lambda Function e S3. O entregável é um repositório organizado contendo anotações e insights adquiridos durante a prática, servindo como material de apoio para os seus estudos e futuras implementações.

## Resumo das Aulas - Passo a Passo

### 1. Entendendo o Amazon S3
- **Conceitos fundamentais**: Buckets, objetos e chaves
  - Bucket: `meu-bucket-exemplo`
  - Objeto: `documentos/arquivo.pdf`
  - Chave: identificador único do objeto
- **Classes de armazenamento**: Standard, IA, Glacier
  - Standard: acesso frequente
  - IA (Infrequent Access): acesso esporádico
  - Glacier: arquivamento de longo prazo
- **Configurações de segurança**: IAM, bucket policies e ACLs
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::meu-bucket/*"
    }]
  }
  ```
- **Versionamento e ciclo de vida** dos objetos
- **Casos de uso**: Backup, hospedagem de sites estáticos, data lakes

### 2. Entendendo o AWS Lambda
- **Arquitetura serverless**: Conceitos e benefícios
  - Sem gerenciamento de servidor
  - Pagamento por execução
  - Escalabilidade automática
- **Triggers e eventos**: S3, API Gateway, CloudWatch
  - S3: upload de arquivo
  - API Gateway: requisições HTTP
  - CloudWatch: eventos programados
- **Runtime environments**: Python, Node.js, Java
  ```python
  def lambda_handler(event, context):
      return {
          'statusCode': 200,
          'body': 'Hello from Lambda!'
      }
  ```
- **Configuração de memória e timeout**
  - Memória: 128MB - 10GB
  - Timeout: máximo 15 minutos
- **Monitoramento com CloudWatch Logs**

### 3. Upload de Arquivos com Processamento e Registro no DynamoDB
- **Fluxo completo**: S3 → Lambda → DynamoDB
  1. Arquivo enviado para S3
  2. S3 dispara evento para Lambda
  3. Lambda processa arquivo
  4. Lambda registra metadados no DynamoDB
- **Configuração de triggers** no S3 para Lambda
  ```yaml
  Events:
    S3Event:
      Type: S3
      Properties:
        Bucket: !Ref S3Bucket
        Events: s3:ObjectCreated:*
  ```
- **Processamento de arquivos**: Validação e transformação
  ```python
  import boto3
  
  def process_file(bucket, key):
      s3 = boto3.client('s3')
      obj = s3.get_object(Bucket=bucket, Key=key)
      # Processar conteúdo
      return metadata
  ```
- **Integração com DynamoDB**: Inserção de metadados
  ```python
  dynamodb = boto3.resource('dynamodb')
  table = dynamodb.Table('FileMetadata')
  table.put_item(Item={
      'file_id': key,
      'size': size,
      'timestamp': timestamp
  })
  ```
- **Tratamento de erros** e retry policies

### 4. Configurando AWS localmente com LocalStack
- **Instalação do LocalStack**: Docker e pip
  ```bash
  # Via Docker
  docker run -d -p 4566:4566 localstack/localstack
  
  # Via pip
  pip install localstack
  localstack start
  ```
- **Configuração do ambiente local**
  ```yaml
  # docker-compose.yml
  version: '3.8'
  services:
    localstack:
      image: localstack/localstack
      ports:
        - "4566:4566"
      environment:
        - SERVICES=s3,lambda,dynamodb
  ```
- **AWS CLI**: Configuração para LocalStack
  ```bash
  aws configure set aws_access_key_id test
  aws configure set aws_secret_access_key test
  aws configure set region us-east-1
  ```
- **Variáveis de ambiente** necessárias
  ```bash
  export AWS_ENDPOINT_URL=http://localhost:4566
  export AWS_DEFAULT_REGION=us-east-1
  ```
- **Verificação dos serviços** disponíveis
  ```bash
  curl http://localhost:4566/health
  ```

### 5. Criando os Recursos
- **Criação de buckets S3** no LocalStack
  ```bash
  aws --endpoint-url=http://localhost:4566 s3 mb s3://meu-bucket-local
  aws --endpoint-url=http://localhost:4566 s3 ls
  ```
- **Deploy de funções Lambda** localmente
  ```bash
  # Criar arquivo ZIP
  zip function.zip lambda_function.py
  
  # Deploy da função
  aws --endpoint-url=http://localhost:4566 lambda create-function \
    --function-name ProcessFile \
    --runtime python3.9 \
    --role arn:aws:iam::123456789012:role/lambda-role \
    --handler lambda_function.lambda_handler \
    --zip-file fileb://function.zip
  ```
- **Configuração de tabelas DynamoDB**
  ```bash
  aws --endpoint-url=http://localhost:4566 dynamodb create-table \
    --table-name FileMetadata \
    --attribute-definitions AttributeName=file_id,AttributeType=S \
    --key-schema AttributeName=file_id,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST
  ```
- **Definição de políticas IAM** básicas
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["s3:*", "dynamodb:*"],
      "Resource": "*"
    }]
  }
  ```
- **Testes de conectividade** entre serviços
  ```bash
  aws --endpoint-url=http://localhost:4566 lambda invoke \
    --function-name ProcessFile \
    --payload '{}' response.json
  ```

### 6. Trabalhando com Arquivos Localmente com LocalStack
- **Upload de arquivos** para S3 local
  ```bash
  # Via CLI
  aws --endpoint-url=http://localhost:4566 s3 cp arquivo.txt s3://meu-bucket-local/
  
  # Via Python
  import boto3
  s3 = boto3.client('s3', endpoint_url='http://localhost:4566')
  s3.upload_file('arquivo.txt', 'meu-bucket-local', 'arquivo.txt')
  ```
- **Execução de funções Lambda** em ambiente local
  ```python
  # Teste local da função
  import json
  from lambda_function import lambda_handler
  
  event = {
      "Records": [{
          "s3": {
              "bucket": {"name": "meu-bucket-local"},
              "object": {"key": "arquivo.txt"}
          }
      }]
  }
  
  result = lambda_handler(event, None)
  print(json.dumps(result, indent=2))
  ```
- **Consultas no DynamoDB** local
  ```bash
  aws --endpoint-url=http://localhost:4566 dynamodb scan \
    --table-name FileMetadata
  ```
- **Debug e logs** das aplicações
  ```python
  import logging
  logger = logging.getLogger()
  logger.setLevel(logging.INFO)
  
  def lambda_handler(event, context):
      logger.info(f"Processando evento: {event}")
      # Lógica da função
  ```
- **Simulação de cenários** reais
  - Teste de falhas de rede
  - Validação de retry policies
  - Monitoramento de performance

### 7. Estudo de Caso
- **Análise de requisitos** do projeto
  - Processamento automático de imagens
  - Redimensionamento e otimização
  - Armazenamento de metadados
  - Notificação de conclusão
- **Arquitetura da solução** proposta
  ```
  Upload → S3 → Lambda → [Resize] → S3 → DynamoDB → SNS
  ```
- **Implementação prática** completa
  ```python
  import boto3
  from PIL import Image
  import json
  
  def lambda_handler(event, context):
      s3 = boto3.client('s3')
      dynamodb = boto3.resource('dynamodb')
      
      for record in event['Records']:
          bucket = record['s3']['bucket']['name']
          key = record['s3']['object']['key']
          
          # Download e processamento
          s3.download_file(bucket, key, '/tmp/original.jpg')
          
          # Redimensionar imagem
          with Image.open('/tmp/original.jpg') as img:
              img.thumbnail((800, 600))
              img.save('/tmp/resized.jpg')
          
          # Upload da imagem processada
          new_key = f"processed/{key}"
          s3.upload_file('/tmp/resized.jpg', bucket, new_key)
          
          # Registrar no DynamoDB
          table = dynamodb.Table('ProcessedImages')
          table.put_item(Item={
              'image_id': key,
              'processed_key': new_key,
              'status': 'completed'
          })
      
      return {'statusCode': 200}
  ```
- **Testes e validação** da solução
  ```bash
  # Teste de upload
  aws s3 cp test-image.jpg s3://image-bucket/
  
  # Verificar processamento
  aws dynamodb scan --table-name ProcessedImages
  ```
- **Otimizações e melhorias** identificadas
  - Implementar cache de imagens
  - Adicionar suporte a múltiplos formatos
  - Configurar Dead Letter Queue
  - Implementar monitoramento detalhado
- **Deploy em ambiente AWS** real
  ```yaml
  # template.yaml (SAM)
  AWSTemplateFormatVersion: '2010-09-09'
  Transform: AWS::Serverless-2016-10-31
  
  Resources:
    ImageProcessor:
      Type: AWS::Serverless::Function
      Properties:
        CodeUri: src/
        Handler: app.lambda_handler
        Runtime: python3.9
        Events:
          S3Event:
            Type: S3
            Properties:
              Bucket: !Ref ImageBucket
              Events: s3:ObjectCreated:*
  ```
