# Control Gym - Sistema de Gestão de Academia

Sistema integrado para gestão operacional, financeira e de treinamento para academias.

---

## Português

### Descrição do Projeto
O Control Gym é uma solução corporativa desenvolvida para centralizar a administração de academias. A aplicação abrange desde o atendimento na recepção (matrícula de alunos e administração de planos) até o módulo de montagem de rotinas de treino individualizadas baseadas no identificador do aluno, além de suporte a controle financeiro e folha de pagamento de colaboradores.

### Arquitetura e Tecnologias
- **Backend:** Java 17, Spring Boot 3 (Spring MVC, Spring Data JPA)
- **Frontend:** JSP (JavaServer Pages), JSTL, Bootstrap 5
- **Persistência de Dados:** MySQL
- **Gerenciador de Dependências:** Apache Maven

### Escopo do Domínio (Fase Inicial)

#### Planos
- Identificador (ID)
- Nome do Plano
- Valor da Mensalidade
- Periodicidade / Duração

#### Alunos
- Identificador (ID)
- Nome Completo
- CPF
- Data de Nascimento
- Plano Vinculado (Chave Estrangeira)
- Altura (Opcional)
- Peso (Opcional)

### Roteiro de Desenvolvimento
- [ ] Fase 1: Módulo de cadastro e manutenção de Planos e Alunos (CRUD completo).
- [ ] Fase 2: Módulo de recepção e controle de frequência.
- [ ] Fase 3: Módulo de prescrição de treinos individualizados por ID de aluno.
- [ ] Fase 4: Módulo financeiro e controle de pagamentos a funcionários.

### Instruções de Instalação e Execução

#### Pré-requisitos
- Java Development Kit (JDK) versão 17 ou superior
- Servidor MySQL 8.x
- Apache Maven 3.8+

#### Configuração do Ambiente
1. Clone o repositório:
   ```bash
   git clone https://github.com/PedroHMachado-dev/control-gym.git
   ```
2. Inicialize o schema no MySQL:
   ```sql
   CREATE DATABASE control_gym;
   ```
3. Atualize as credenciais de acesso ao banco de dados no arquivo `src/main/resources/application.properties`.
4. Compile e execute a aplicação via Maven:
   ```bash
   mvn spring-boot:run
   ```
5. Acesse o sistema através do endereço: `http://localhost:8080`

---

## English

### Project Overview
Control Gym is an enterprise management system designed to centralize gym administration. The application covers front-desk operations (member onboarding and membership plan administration), financial modules including staff payroll, and personalized workout routine planning indexed by member ID.

### Architecture and Technologies
- **Backend:** Java 17, Spring Boot 3 (Spring MVC, Spring Data JPA)
- **Frontend:** JSP (JavaServer Pages), JSTL, Bootstrap 5
- **Data Persistence:** MySQL
- **Build & Dependency Management:** Apache Maven

### Domain Model (Initial Phase)

#### Membership Plans
- Identifier (ID)
- Plan Name
- Price
- Billing Period / Duration

#### Members (Students)
- Identifier (ID)
- Full Name
- Tax ID / CPF
- Date of Birth
- Associated Plan (Foreign Key)
- Height (Nullable)
- Weight (Nullable)

### Development Roadmap
- [ ] Phase 1: Member and Plan management module (full CRUD operations).
- [ ] Phase 2: Reception and check-in tracking.
- [ ] Phase 3: Customized workout prescription module by member ID.
- [ ] Phase 4: Financial module and staff payroll management.

### Installation and Setup

#### Prerequisites
- Java Development Kit (JDK) 17+
- MySQL Server 8.x
- Apache Maven 3.8+

#### Setup Guide
1. Clone the repository:
   ```bash
   git clone https://github.com/PedroHMachado-dev/control-gym.git
   ```
2. Initialize the database schema in MySQL:
   ```sql
   CREATE DATABASE control_gym;
   ```
3. Configure your database credentials in `src/main/resources/application.properties`.
4. Build and run the application using Maven:
   ```bash
   mvn spring-boot:run
   ```
5. Access the system via: `http://localhost:8080`