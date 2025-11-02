# CodeGirls_AWS_CloudFormation
Insights adquiridos durante a aula.

# 🧱 AWS CloudFormation 

## O que é o CloudFormation?
O AWS CloudFormation é um serviço da AWS que permite criar, atualizar e gerenciar infraestrutura na nuvem usando templates em vez de fazer tudo manualmente na console.  Isso é chamado de Infraestrutura como Código (IaC), pois define recursos como S3, EC2, Lambda, DynamoDB e muito mais diretamente em arquivo.


## ✅ Benefícios
- Automatização: cria recursos de forma automática, evitando erros manuais  
- Padronização: mantém consistência entre ambientes (dev, stage, prod)  
- Reprodutibilidade: o mesmo template pode ser usado várias vezes  
- Versionamento: templates podem ser versionados junto com o código  
- Controle de mudanças: permite aplicar updates de forma organizada e segura  



## 📝 Formatos de templates
O CloudFormation aceita templates nos formatos:  
- YAML (mais legível e recomendado atualmente)  
- JSON (padrão antigo, menos legível)

Exemplo rápido em YAML:


yaml

Resources:

  MeuBucketS3:
  
    Type: AWS::S3::Bucket


---
Benefícios principais:  
- Automatização e padronização de infraestrutura  
- Reprodutibilidade e versionamento  
- Controle de mudanças seguro e organizado  

CloudFormation x Terraform:  
- CloudFormation: nativo AWS, YAML/JSON, ideal para ambientes 100% AWS  
- Terraform: multi-cloud, HCL, ideal para ambientes mistos e flexíveis

Em resumo, o AWS CloudFormation é uma ferramenta essencial para quem quer gerenciar infraestrutura na AWS de forma automatizada, padronizada e segura.  
Usando templates declarativos, é possível criar, atualizar e reproduzir ambientes rapidamente, reduzindo erros manuais e facilitando o versionamento.  

