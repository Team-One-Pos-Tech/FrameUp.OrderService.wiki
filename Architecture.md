**Documentação Técnica da Arquitetura da Aplicação**

### Contexto Geral
Esta documentação descreve a arquitetura de uma aplicação distribuída que opera em um ambiente multi-cloud, com serviços implantados principalmente no Azure Cloud e integrações externas com MinIO Cloud e Mail Cloud. O objetivo principal é detalhar os componentes, suas funções e as interações entre eles.


![Grupo 1 - Pos Tech - Architecture](https://github.com/user-attachments/assets/712875ed-59e9-423a-83ab-4bf3115f8d61)


### Componentes da Arquitetura

#### **Azure Cloud**
A aplicação está hospedada em um ambiente de nuvem Azure com os seguintes componentes principais:

1. **Virtual Private Cloud (VPC)**:
   - Hospeda os serviços internos da aplicação.
   - Garante comunicação segura entre os componentes.

2. **Load Balancer**:
   - Responsável por distribuir requisições entre os serviços internos (Order, Identity e Process).
   - Fornece alta disponibilidade e escalabilidade.

3. **Serviços**:
   - **Order Service**:
     - Gerencia pedidos da aplicação.
     - Comunica-se com o RabbitMQ para processamento de mensagens.
   - **Identity Service**:
     - Responsável pela autenticação e autorização dos usuários.
     - Também utiliza o RabbitMQ para notificações e eventos.
   - **Process Service**:
     - Executa tarefas internas relacionadas ao processamento de dados e integrações externas.

4. **RabbitMQ**:
   - Middleware de mensagens usado para comunicação assíncrona entre os serviços.
   - Os volumes do RabbitMQ estão armazenados dentro do VPC para garantir persistência de dados.

5. **Database**:
   - Banco de dados relacional para armazenamento de informações da aplicação.
   - Possui volume dedicado para armazenamento persistente.

6. **VPC Gateway**:
   - Facilita a comunicação segura entre o VPC no Azure Cloud e os serviços externos no MinIO Cloud e Mail Cloud.

#### **MinIO Cloud**
1. **MinIO Bucket Service**:
   - Utilizado para armazenar objetos e arquivos, como logs, imagens e backups.
   - Integrado ao VPC através do gateway para comunicação eficiente.

#### **Mail Cloud**
1. **Mail Service**:
   - Responsável por enviar e-mails transacionais e de notificação.
   - Integrado ao VPC via RabbitMQ e o VPC Gateway para envio de mensagens.

### Fluxo de Dados
1. O **Load Balancer** distribui requisições para os serviços (Order, Identity e Process).
2. Os serviços utilizam o **RabbitMQ** para comunicação assíncrona, garantindo que eventos e mensagens sejam processados independentemente.
3. O **Order Service** e o **Process Service** realizam operações que dependem de dados armazenados no **Database**.
4. Dados e arquivos gerados pelos serviços são armazenados no **MinIO Bucket Service**.
5. Notificações e e-mails transacionais são enviados pelo **Mail Service**, integrado ao RabbitMQ para processamento de mensagens relacionadas a eventos de comunicação.

### Integrações Externas
- **MinIO Cloud**: Oferece armazenamento de objetos acessado pelo VPC.
- **Mail Cloud**: Garante comunicação externa por e-mail.

### Padrões de Arquitetura
- **Alta Disponibilidade**: Implementada através do Load Balancer e da escalabilidade horizontal dos serviços.
- **Resiliência**: Uso de RabbitMQ para desacoplar componentes e garantir robustez na troca de mensagens.
- **Segurança**: O VPC isola os componentes internos, enquanto o VPC Gateway gerencia comunicação segura com serviços externos.

### Considerações Finais
Esta arquitetura foi projetada para suportar aplicações de alta demanda, aproveitando recursos da nuvem para escalabilidade, segurança e integração. A utilização de serviços como RabbitMQ e o VPC Gateway reforçam a modularidade e manutenção da solução.

