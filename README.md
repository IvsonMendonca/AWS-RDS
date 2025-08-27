# Banco de Dados Relacional na Nuvem

Este projeto demonstra como criar, configurar e interagir com um banco de dados relacional gerenciado na nuvem, garantindo alta disponibilidade e integração com uma aplicação web.

## Objetivos
- Criar uma instância de banco de dados segura e escalável.
- Permitir acesso controlado a partir de servidores web.
- Interagir com o banco de dados usando uma aplicação web.
- Observar replicação automática entre diferentes zonas de disponibilidade.

## Principais Etapas

### 1. Grupo de Segurança
- Criar regras para permitir que servidores web se conectem ao banco.
- Abrir porta específica do banco (ex.: MySQL 3306) apenas para instâncias autorizadas.

### 2. Configuração de Subnets
- Definir quais subnets da VPC podem hospedar o banco.
- Garantir múltiplas zonas de disponibilidade para alta disponibilidade.

### 3. Criação da Instância de Banco
- Provisionar instância relacional (MySQL) com Multi-AZ.
- Configurar credenciais, classe de instância e armazenamento.
- Desativar backups automáticos para testes rápidos (opcional).

### 4. Integração com Aplicação Web
- Conectar a aplicação web usando endpoint, usuário e senha do banco.
- Testar criação, edição e exclusão de registros.
- Observar a replicação automática entre zonas de disponibilidade.

## Resultados
- Banco de dados operacional, seguro e acessível pela aplicação web.
- Alta disponibilidade configurada e dados replicados automaticamente.
- Experiência prática de integração entre aplicação e banco de dados na nuvem.

---

## 5. Passo a Passo para Configuração

### 5.1 Criar um Grupo de Segurança (Security Group)
1. Vá em **Serviços → VPC → Security Groups**.  
2. Clique em **Create security group**:  
   - **Nome:** DB Security Group  
   - **Descrição:** Permit access from Web Security Group  
   - **VPC:** Lab VPC  
3. Adicione regra de entrada:  
   - **Tipo:** MySQL/Aurora (3306)  
   - **Fonte:** Web Security Group  
4. Clique em **Create security group**.  

### 5.3 Criar um DB Subnet Group
1. Vá em **Serviços → RDS → Subnet groups**.  
2. Clique em **Create DB Subnet Group**:  
   - **Nome:** DB Subnet Group  
   - **Descrição:** DB Subnet Group  
   - **VPC:** Lab VPC  
3. Adicione subnets em duas Availability Zones:  
   - Zona 1 → 10.0.1.0/24  
   - Zona 2 → 10.0.3.0/24  
4. Clique em **Create**.  

### 5.4 Criar uma Instância RDS Multi-AZ
1. Vá em **Databases → Create database → Standard create**.  
2. Configure:  
   - **Engine:** MySQL (versão mais recente)  
   - **Template:** Dev/Test  
   - **Disponibilidade:** Multi-AZ DB Instance  
3. Configuração da instância:  
   - **DB instance identifier:** lab-db  
   - **Master username:** main  
   - **Master password:** lab-password  
   - **DB instance class:** db.t3.medium  
   - **Storage type:** General Purpose (SSD)  
4. Conectividade:  
   - **VPC:** Lab VPC  
   - **Security group:** DB Security Group  
5. Configurações adicionais:  
   - **Initial database name:** lab  
   - Desative **Enable automated backups**  
6. Clique em **Create database**.  
7. Aguarde até a instância ficar **Available** (~4 minutos).  
8. Copie o **Endpoint** para uso posterior.  

### 5.5 Interagir com o Banco de Dados
1. Copie o IP do WebServer e abra no navegador.  
2. Clique no link **RDS** na aplicação web.  
3. Configure a conexão:  
   - **Endpoint:** cole o endpoint copiado  
   - **Database:** lab  
   - **Username:** main  
   - **Password:** xxx-xxxxxxxx  
4. Clique em **Enviar**.  
5. Teste criando, editando e removendo registros.  
6. Os dados são persistidos no RDS e replicados automaticamente.  

---

## 6. Tabela Resumida de Conexão

| Parâmetro   | Valor                        |
|------------|-------------------------------|
| Endpoint   | Copie e cole o seu aqui       |
| Porta      | 3306                          |
| Usuário    | main                          |
| Senha      | xxx-xxxxxxxx                  |
| Database   | lab                           |

---

## 7. Conclusão do Laboratório
- Você concluiu o laboratório com sucesso!  
- Clique em **End Lab → Sim** para encerrar.  
- O painel indicará que a instância foi deletada, podendo fechar a mensagem.
