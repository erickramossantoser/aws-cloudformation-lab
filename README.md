# Implementando sua Primeira Stack com AWS CloudFormation

## Sobre o desafio

Este repositório foi criado para documentar meus estudos e aprendizados durante o laboratório de AWS CloudFormation da DIO.

O objetivo do desafio foi entender na prática como funciona o CloudFormation, como criar uma Stack e como utilizar Infrastructure as Code para automatizar a criação de recursos na AWS.

Durante a atividade, consegui perceber melhor como a infraestrutura pode ser descrita em um arquivo e criada de forma mais organizada, sem precisar configurar tudo manualmente pelo console.

---

## O que é AWS CloudFormation?

O AWS CloudFormation é um serviço da AWS que permite criar recursos através de arquivos de configuração, chamados de templates.

Ao invés de criar cada recurso manualmente pelo console, podemos descrever a infraestrutura em código e deixar que a AWS faça a criação automaticamente.

Durante o laboratório, entendi melhor como grandes empresas conseguem criar ambientes inteiros de forma mais rápida, padronizada e com menos chance de erro.

---

## O que é uma Stack?

Uma Stack é um conjunto de recursos criados e gerenciados pelo CloudFormation.

No laboratório, foi criada uma Stack simples contendo um Security Group, que funciona como um firewall dentro da AWS.

Uma das partes mais interessantes foi perceber que uma Stack pode conter vários recursos diferentes, como:

- EC2
- S3
- RDS
- VPC
- Security Groups

Tudo isso pode ser criado automaticamente através de um único template.

---

## O que é Infrastructure as Code (IaC)?

Infrastructure as Code é a prática de criar e gerenciar infraestrutura utilizando código.

Em vez de configurar tudo manualmente, escrevemos um arquivo descrevendo os recursos que queremos criar.

Isso facilita:

- Automação
- Reutilização
- Organização
- Padronização dos ambientes

Para mim, a ideia principal foi entender que a infraestrutura também pode ser versionada e documentada, assim como o código de uma aplicação.

---

## Template utilizado

Para realizar o laboratório, foi utilizado um template simples em YAML para criar um Security Group.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Stack simples para criar um Security Group como firewall

Resources:
  MeuFirewall:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Firewall criado via CloudFormation
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
```

---

## Capturas de tela

### Stack criada com sucesso

![Stack criada com sucesso](images/stack-create-complete.png)

### Template utilizado

![Template utilizado](images/template-cloudformation.png)

### Recursos criados pela Stack

![Recursos criados pela Stack](images/resources-stack.png)

---

## O que aprendi

Durante este desafio eu aprendi:

- O que é AWS CloudFormation.
- O conceito de Infrastructure as Code.
- O que são templates.
- O que são Stacks.
- Como criar recursos automaticamente através de código.
- Como criar uma Stack simples de firewall utilizando Security Group.
- Como visualizar os recursos criados pelo CloudFormation.

Também entendi que o CloudFormation ajuda a evitar configurações manuais repetitivas, deixando o processo mais organizado e fácil de reproduzir.

---

## Conclusão

Esse laboratório me ajudou a entender melhor como a automação de infraestrutura funciona na AWS.

Foi interessante ver na prática a criação de uma Stack através de um template e perceber como esse processo pode economizar tempo e evitar erros quando comparado à criação manual dos recursos.

Além da parte técnica, o desafio também foi importante para praticar documentação no GitHub e registrar os aprendizados de forma mais clara.