# AWS CloudFormation Lab

## Introdução
Este repositório documenta minha prática com **AWS CloudFormation**, aplicando os conceitos aprendidos nas aulas da DIO e implementando uma infraestrutura automatizada na AWS.

## Objetivos do Laboratório
- Aplicar conceitos de **Infraestrutura como Código (IaC)** usando CloudFormation.
- Criar e gerenciar stacks automatizadas na AWS.
- Documentar processos técnicos de forma clara e organizada.

## Conceitos Abordados
- **AWS CloudFormation**: ferramenta de infraestrutura como código para criar e gerenciar recursos AWS.
- **Stacks**: conjunto de recursos AWS gerenciados como uma unidade.
- **Templates**: arquivos JSON ou YAML que definem recursos, parâmetros e outputs.
- **Parâmetros e Outputs**: personalização de recursos e retorno de informações importantes da stack.
- **Atualização e exclusão de stacks**: boas práticas para gerenciar alterações sem impactar recursos críticos.

## Stack Implementada
O template utilizado neste laboratório cria os seguintes recursos:  

1. **Bucket S3** chamado `meu-bucket-dio-exemplo`.
2. **Instância EC2** do tipo `t2.micro` com Amazon Linux 2.
3. **Outputs**: ID da instância EC2 e nome do bucket S3.

### Template CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Template básico de AWS CloudFormation com EC2 e S3

Resources:

  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-bucket-dio-exemplo

  MinhaInstanciaEC2:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0c02fb55956c7d316  # Amazon Linux 2 na região us-east-1
      Tags:
        - Key: Name
          Value: MinhaInstanciaDIO

Outputs:

  BucketNameOutput:
    Description: Nome do bucket S3 criado
    Value: !Ref MeuBucketS3

  EC2InstanceIdOutput:
    Description: ID da instância EC2 criada
    Value: !Ref MinhaInstanciaEC2 
```
    
## Insights e Aprendizados
- Aprendi a automatizar a criação de múltiplos recursos com um único template.
- Descobri como parâmetros tornam os templates reutilizáveis em diferentes ambientes.
- Entendi a importância de planejar os Outputs para facilitar integração com outras aplicações.

## Conclusão
Este laboratório consolidou meu conhecimento em infraestrutura como código com AWS CloudFormation. A prática permitiu aplicar conceitos teóricos em um ambiente real, criar recursos automatizados e documentar todo o processo de forma clara.O repositório serve como material de apoio para futuras implementações e como demonstração do aprendizado adquirido durante o curso.
