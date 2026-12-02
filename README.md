# Linketinder MVP — Acelera ZG

Projeto desenvolvido como parte do desafio técnico do **Acelera ZG**. O **Linketinder** é uma plataforma de conexões profissionais executada via terminal (CLI), voltada para o cadastro, visualização e match entre **candidatos e empresas**.

O projeto conta com um backend em **Groovy** e um frontend web em **TypeScript**, estruturado com foco em Programação Orientada a Objetos (POO), separação de responsabilidades, Clean Code e versionamento semântico.

---

##  Tecnologias Utilizadas

### Backend
*   **Groovy:** Linguagem principal do backend.
*   **Gradle:** Gerenciamento do projeto, build e execução.
*   **PostgreSQL & JDBC:** Banco de dados relacional e persistência.
*   **Spock Framework:** Testes automatizados.

### Frontend
*   **TypeScript, HTML5, CSS3:** Estrutura e estilização.
*   **Vite:** Ferramenta de desenvolvimento e build.
*   **Chart.js:** Gráficos de competências.
*   **Country State City:** API para carregamento de países e estados.
*   **LocalStorage:** Persistência local no navegador.

### Controle de Versão
*   **Git e GitHub**

---

##  Funcionalidades

### Listagem de Perfis
*   **Candidatos:** Apresenta Nome, CPF, Estado e Competências.
*   **Empresas:** Apresenta Nome, CNPJ, País, Estado e Competências desejadas.

### Cadastro Dinâmico
Permite cadastrar novos perfis durante a execução do programa. As competências podem ser informadas separadas por vírgula (ex: `Java, Groovy, Python`), e o sistema as converte automaticamente em uma lista.

---

##  Como Executar

### Via IntelliJ IDEA (Backend)
1. Clone este repositório e abra a pasta no IntelliJ IDEA.
2. Aguarde a sincronização do Gradle.
3. Execute o método `main` em: `src/main/groovy/br/com/zg/acelera/Main.groovy`.
4. Interaja através do console da IDE.

### Via Terminal (Backend)
Na raiz do projeto:
*   **Linux / macOS:** `./gradlew run`
*   **Windows:** `gradlew run`

---

##  Arquitetura e Estrutura do Projeto (Backend)

O projeto utiliza uma organização baseada na separação de responsabilidades:

```text
src/main/groovy/br/com/zg/acelera/
├── Main.groovy       # Ponto de entrada da aplicação
├── model/            # Entidades e contratos (IPessoa, Candidato, Empresa)
├── view/             # Interação com o usuário via terminal (MenuView)
├── service/          # Lógica de negócio e fluxo (GerenciadorDePerfisService)
├── dao/              # Persistência de dados e conexão JDBC
└── repository/       # Armazenamento e gerenciamento de dados em memória
```
## Atualizações e Evolução do Projeto

### 1. Sistema de Curtidas e Painel de Matches

Entidade Curtida: Elo central para registrar interesse do candidato na vaga e o aceite da empresa.

Match Automatizado: O Match exige reciprocidade na mesma instância de relacionamento.

Painel Visual: Relatório em tempo real no terminal, diferenciando os status [ MATCH! ] e [ PENDENTE ].

Isolamento Seguro: Uso de repositório em memória (curtidasSimulacao) para proteger dados oficiais durante testes.

### 2. Testes Automatizados (Spock Framework)

Testes Unitários: Validação rigorosa de regras de negócio (CPF, CNPJ, e-mail, idade, CEP) independentes de infraestrutura.

Testes de Integração: Validação da comunicação direta dos DAOs com o PostgreSQL (CRUD completo e cleanup).

**Testes de Cadastro:** Implementados testes para verificar a inserção de novos candidatos e empresas nas listas do sistema, garantindo que o cadastro adicione corretamente os novos elementos. 

**Testes de Criação de Objetos:** Adicionados testes para validar a criação das entidades `Candidato` e `Empresa`, verificando seus principais atributos. 

**Testes de Validação:** Criados testes unitários para as regras de validação de candidatos e empresas, contemplando entradas válidas e inválidas. 

**Testes de Fronteira:** Adicionados casos para verificar os limites das validações, como idade, CPF, CNPJ e CEP. 

**Organização dos Testes:** Os testes foram separados em classes `Spec`, mantendo cada unidade do sistema testada de forma independente. 

### 3. Implementação FrontEnd (TypeScript)

O sistema possui anonimização bilateral: candidatos são anônimos para a empresa, e a identidade da empresa é omitida na vaga vista pelo candidato.

**Tecnologias utilizadas**

TypeScript — linguagem utilizada para a implementação da lógica da aplicação. 

HTML5 — estrutura das páginas e formulários. 

CSS3 — estilização, responsividade e organização visual da interface. 

Vite — ferramenta utilizada para desenvolvimento e execução do frontend. 

Chart.js — criação do gráfico de competências no perfil da empresa. 

Country State City (@countrystatecity/countries-browser) — carregamento de países e estados no cadastro de empresas.

LocalStorage — persistência dos dados cadastrados no navegador. 


Estrutura do Frontend:
Plaintext

```text
Frontend/
├── index.html
├── package.json
├── src/
│   ├── main.ts
│   ├── style.css
│   ├── components/  # Componentes reutilizáveis (Menu)
│   ├── model/       # Entidades (Candidato, Empresa, Vaga)
│   ├── repository/  # Armazenamento local
│   ├── service/     # Regras de negócio e cadastros
│   └── view/        # Telas e listas
```

Como executar o frontend:

```text
cd Frontend
npm install
npm run dev
```
Para gerar a versão de produção: npm run build

### 4. Índice de Afinidade

Foi implementado um índice de afinidade entre candidatos e empresas com base nas competências em comum:
Afinidade = (competências em comum / competências do candidato) × 100
O sistema normaliza as entradas (ignorando case e espaços) e a regra foi centralizada em src/service/calcularAfinidade.ts.

Também foi adicionada, de forma opcional, a exibição do percentual de afinidade na lista de candidatos do perfil da empresa, mantendo a identidade dos candidatos anônima.

**Como funciona**

O percentual é calculado pela quantidade de competências em comum entre candidato e empresa, dividida pela quantidade total de competências do candidato:


```text

Afinidade = (competências em comum / competências do candidato) × 100

```


Exemplo:


```text

Candidato: Java, Groovy, Python, Git

Empresa: Java, Python, React


Competências em comum: Java e Python

Afinidade: 2 / 4 × 100 = 50%

```
O sistema também normaliza as competências, ignorando diferenças de maiúsculas, minúsculas e espaços.

### 5. Modelagem de Banco de Dados (Parte 1)

Desenvolvimento da modelagem e criação do Banco de Dados Relacional (PostgreSQL).

Estrutura Principal: candidato (PK CPF), empresa (PK CNPJ), competencia, vaga.

Tabelas Auxiliares: candidato_competencia, empresa_competencia, vaga_competencia, curtida e match_vaga para lidar com relações N:N.

Lógica de Match no Banco de Dados (Desafio Bônus)


Para suportar o principal caso de uso do LinkeTinder (o "Match"), o banco de dados foi modelado introduzindo duas tabelas estratégicas: `curtida` e `match`.


**Como funciona o fluxo de dados:**

**Registro da Curtida da Empresa:** A empresa seleciona uma de suas vagas ao curtir um candidato. O registro em `curtida` associa candidato, empresa e vaga; a curtida do candidato continua associada à vaga e não é alterada por esse fluxo.

**Validação e Integridade:** O match só é criado quando ambas as curtidas apontam para a mesma vaga. A chave estrangeira composta garante que a vaga selecionada pertença à empresa. Curtidas antigas da empresa sem vaga permanecem como legado e não criam novos matches.

**O Evento de Match:** 
A aplicação (backend) verifica a reciprocidade independentemente de quem curtiu primeiro e grava o resultado em `match_vaga`. Os nomes permanecem ocultos até o match; após a confirmação, nenhuma das curtidas que o formou pode ser removida.


As queries de inserção e simulação desta lógica encontram-se no arquivo SQL principal do repositório.

Para bancos já existentes, aplique `BancoDeDados/Migracao_CurtidaEmpresaPorVaga.sql` antes de iniciar o backend com este fluxo.
## Modelo DER:

![Diagrama DER](BancoDeDados/DER%20-%20LinkeTinder.png)

### 6. Migração para JDBC e DAO (Parte 2)

Transição do armazenamento em memória para PostgreSQL via JDBC.

Criada a classe ConexaoBD e os DAOs específicos (CandidatoDAO, EmpresaDAO, CompetenciaDAO, VagaDAO).

Fluxo: Menu → Service → DAO → JDBC → PostgreSQL.

 
### Atualização - Boas Práticas

Separação de Responsabilidades (SRP):** Desacoplamento da manipulação do DOM, regras de negócio e eventos em funções especializadas. 

Validações Padronizadas:** Isolamento de expressões regulares em constantes nomeadas e aplicação de métodos defensivos com `.trim()`. 

Integridade de Dados (Cascade Delete):** Remoção automática de registros órfãos (matches e curtidas) na camada de persistência simulada ao excluir entidades. 

Otimização DRY:** Reutilização de rotinas de normalização e cálculo de afinidade por competências. 




### Atualização - Aplicação dos princípios SOLID

A refatoração da camada de persistência e negócios foi guiada pelos pilares do SOLID:


1. (Princípio da Responsabilidade Única - SRP) 

Onde se aplica: As classes de validação (ValidarCandidato, ValidarEmpresa) e os DAOs possuem propósitos estritos. Os DAOs cuidam exclusivamente da persistência SQL, enquanto as regras de consistência de dados residem isoladamente nos serviços de validação, testadas de forma unitária e pura.

2. (Princípio Aberto/Fechado - OCP)

Onde se aplica: As classes DAO implementam contratos abstratos (ICandidatoDAO, ICurtidaDAO, IMatchDAO, etc.). É possível estender ou trocar a tecnologia de persistência no futuro sem modificar a estrutura de consumo dos dados.

3.  (Princípio da Substituição de Liskov - LSP)

Onde se aplica: Todas as classes concretas de persistência (CandidatoDAO, EmpresaDAO, etc.) podem ser substituídas por suas respectivas interfaces em qualquer ponto da aplicação ou nos testes automatizados, sem que isso afete o comportamento esperado do sistema.

4.  (Princípio da Segregação de Interfaces - ISP)

Onde se aplica: Em vez de uma interface monolítica genérica para todos os acessos a banco, criamos contratos enxutos e específicos para cada entidade (IMatchDAO, ICurtidaDAO, ICandidatoDAO), garantindo que nenhuma classe implemente métodos desnecessários.

5.  (Princípio da Inversão de Dependência - DIP)

Onde se aplica: Os DAOs deixaram de acoplar instâncias estáticas de conexão de banco de dados. Agora, utilizam o princípio de Injeção de Dependência via Construtor, recebendo a interface IConexaoFactory (ConexaoBD), o que facilita imensamente o isolamento em testes de integração.


### Atualização: Refatoração, Clean Code e Padrões de Projeto

O sistema passou por uma rigorosa revisão arquitetural focada em excelência técnica, aplicando princípios avançados de Orientação a Objetos, SOLID e Clean Code:

**Padrões de Projeto (Design Patterns):**

Command: Substituição da estrutura rígida de switch-case na camada de visualização (MenuView) por um roteamento dinâmico de comandos.

Template Method: Aplicado na estrutura das classes DAO para padronizar a ordem de execução das operações repetitivas de persistência.

Factory & Singleton: Centralização e gerenciamento restrito das conexões com o banco de dados PostgreSQL.

**SOLID e Boas Práticas:**

Princípio DRY (Don't Repeat Yourself): Centralização das lógicas de validação (como tamanho de CPF, CNPJ e CEP) na classe utilitária ValidacaoUtils.

Princípio OCP (Open/Closed Principle): Menu principal refatorado para ser extensível sem necessidade de modificar o código base.

Otimização: Resolução de warnings apontados por análise estática, remoção de código morto (variáveis, parâmetros e DAOs ociosos) e conversão de métodos sem estado para static.

# Relatório de Refatoração e Correções do Projeto


---

## 1. Principais Correções Pontuais no Código

* **Adequação de Injeção de Dependências:**
    * Correção no construtor de `EmpresaDAO`, garantindo a injeção explícita de `CompetenciaDAO` para gerenciamento atômico das competências da organização.
    * Reestruturação do `GerenciadorDePerfisService` para receber seus DAOs e sub-serviços (`GerenciadorDeVagasService`) via construtor, eliminando dependências estáticas ocultas ou inicializações acopladas.
* **Consistência de Retorno e Exceções de Domínio:**
    * Correção no tratamento de integridade de regras de negócio em `processarPossivelMatch`: agora lança adequadamente `IllegalStateException` quando um match duplicado é detectado, impedindo escritas redundantes.
* **Tratamento de I/O e Conversão de Tipos nos Commands:**
    * Tratamento defensivo de parsing numérico (`NumberFormatException`) para inputs de usuário em opções de menu, IDs e idade, evitando que falhas de digitação quebrem o fluxo do terminal.
    * Sanitização de entradas em lote com `.split(",").collect { it.trim() }` para cadastro e atualização de competências.
* **Cobertura Abrangente de Testes Automatizados (Spock):**
    * Criação de especificações unitárias para a camada de comandos (`CommandPattern`), isolando interações de I/O via simulação de `Scanner` e mockando chamadas dos Controllers.
    * Correção dos testes de integração de DAOs (`VagaDAOSpec` e `VagaCompetenciaDAOSpec`) com isolamento por ambiente e blocos `cleanup:` explícitos para limpeza no PostgreSQL.

---

## 2. Ganhos Arquiteturais com o MVC

* **Desacoplamento Rigoroso entre Visão e Negócio:**
    * A camada de apresentação (View / CLI Commands) foi restrita à captura de entradas do usuário e renderização de saídas no console. Nenhuma regra de banco de dados ou cálculo de match reside mais dentro dos comandos.
* **Centralização das Ações nos Controllers:**
    * As classes Controller atuam agora como fronteiras claras da aplicação, recebendo os modelos da View, validando os dados, acionando os Services correspondentes e devolvendo estruturas padronizadas de resposta (`status` e `dados/mensagem`).
* **Preservação e Integridade da Camada Model:**
    * As entidades (`Candidato`, `Empresa`, `Vaga`) tornaram-se modelos de dados puros, com persistência delegada aos DAOs e orquestração controlada pelos Services, eliminando lógica dispersa.
* **Alta Testabilidade e Manutenibilidade:**
    * A separação de responsabilidades viabilizou o isolamento completo de cada camada com o Spock Framework: comandos são testados mockando controllers, controllers são testados mockando services, e DAOs são validados com base em transações reais ou conexões isoladas.

# Atualização - Backend API REST

API RESTful do projeto Linketinder

## Recursos Utilizados

* **Linguagem:** Groovy e Java
* **Servidor de Aplicação:** Apache Tomcat
* **Banco de Dados:** PostgreSQL (Driver JDBC puro)
* **Manipulação de JSON:** biblioteca Gson (Google)
* **Testes Unitários:** Spock Framework (BDD) e JUnit

##  Estratégia e Arquitetura

Para suprir a ausência de frameworks mágicos, a arquitetura foi desenhada aplicando padrões de projeto clássicos:

1. **Roteamento e Endpoints:** Utilização da anotação `@WebServlet("/api/...")` para mapeamento direto das rotas.
2. **Injeção de Dependências (Manual):** O ciclo de vida do Servlet foi aproveitado sobrescrevendo o método `init()`. Nele, a conexão, DAOs, Services e Controllers são instanciados e encadeados manualmente (Inversão de Controle raiz).
3. **Parse de Requisições:** A leitura dos payloads é feita processando os fluxos nativos `req.getReader()` com um `BufferedReader`, convertendo o texto puro para objetos da modelagem através do `Gson`.
4. **Respostas HTTP:** Configuração manual dos cabeçalhos (`setContentType`, `setCharacterEncoding`) e definição explícita dos status codes (`200 OK`, `201 Created`, `400 Bad Request`).
5. **Persistência (DAO):** Abstração das regras de SQL em classes DAO, utilizando transações manuais e o método `EXISTS` para consultas de alta performance no banco.

## ▶️ Como Executar e Testar o Projeto

A forma mais recomendada de rodar este projeto é utilizando a sua IDE (IntelliJ IDEA ou Eclipse) com um servidor Tomcat local configurado, e testar as rotas utilizando o Postman ou Insomnia.

**Passo a passo no IntelliJ IDEA:**

1. **Clone o repositório e abra o projeto:**
   Faça o git clone e abra a pasta do projeto no IntelliJ. Deixe o Gradle sincronizar as dependências.

2. **Configure o Servidor Tomcat Local:**
  * No canto superior direito do IntelliJ, clique em **"Add Configuration"** (ou "Edit Configurations").
  * Clique no botão **`+`** (Add New Configuration) e escolha **Tomcat Server -> Local**.
  * Em "Application server", aponte para a pasta onde o Tomcat está instalado no seu computador.

3. **Adicione o Projeto ao Servidor:**
  * Ainda na tela de configuração do Tomcat, vá para a aba **Deployment**.
  * Clique no botão **`+`** e selecione **Artifact**.
  * Escolha a opção terminada em **`war exploded`** (ex: `linketinder:war exploded`).
  * No campo **Application context** (logo abaixo), deixe apenas `/` para facilitar as URLs. Clique em Apply e OK.

4. **Subir a Aplicação:**
  * Clique no botão verde de **Play** (Run) ou **Debug**.
  * O servidor Tomcat vai iniciar e a sua API estará rodando localmente.

5. **Testando com o Postman:**
  * Abra o Postman (ou Insomnia).
  * Crie requisições apontando para o seu `localhost`.
  * Exemplo de requisição GET: `http://localhost:8080/api/matches?cpf=11122233394`
  * Exemplo de requisição POST (JSON) para a rota `http://localhost:8080/api/matches` para testar curtidas.

# Atualização - Integrar Front/back

##  Recursos e Tecnologias Utilizadas

A solução foi arquitetada separando claramente as responsabilidades entre cliente e servidor, priorizando o uso de ferramentas nativas e padrões de projeto consolidados.

### Frontend
- **TypeScript & HTML5/CSS3:** Construção de uma Single Page Application (SPA) utilizando tipagem estrita para maior segurança, sem uso de frameworks de UI. A manipulação do DOM e o roteamento de componentes foram feitos "vanilla".
- **Vite:** Ferramenta de build e empacotamento de módulos (bundler), otimizando o carregamento dos scripts TypeScript e a recarga rápida durante o desenvolvimento.
- **Fetch API:** Utilizada para chamadas RESTful assíncronas ao backend, garantindo a persistência do estado (ex: corações de curtidas e apertos de mão para matches).
- **Chart.js:** Biblioteca leve de visualização de dados utilizada para renderizar os gráficos de competências no painel da empresa.

### Backend
- **Groovy & Java:** Linguagens principais utilizadas na construção das regras de negócio, aproveitando a sintaxe limpa do Groovy e a robustez da JVM.
- **Servlets (Jakarta/Javax):** O roteamento HTTP (GET, POST, DELETE, PUT) foi implementado puramente com Servlets, lidando com a extração e formatação de payloads JSON na mão, garantindo a restrição de "zero frameworks".
- **Padrões de Projeto (MVC):**
  - **Controllers:** Orquestram as requisições HTTP e as formatam.
  - **Services:** Isolam a lógica de negócio (como o cálculo de matches).
  - **DAOs (Data Access Objects):** Centralizam as operações de persistência abstratas.
- **PostgreSQL:** Banco de dados relacional escolhido para garantir integridade referencial entre Candidatos, Empresas, Vagas e a tabela associativa de Matches. Comunicação via JDBC nativo.
- **Spock Framework:** Utilizado estritamente para a camada de testes unitários e de integração no backend (Test-Driven Development).

---
 
##  Arquitetura da Solução

O projeto segue a arquitetura REST. O Frontend age como um cliente consumindo a API disponibilizada pelo Tomcat/Servlet. O estado de navegação é protegido por validadores (checagem de sessão) e os dados trafegados seguem estruturas estritas de JSON, garantindo que máscaras de entrada (como CPF e CNPJ) sejam tratadas tanto no lado do cliente (Regex) quanto higienizadas no servidor.

### Atualização - Consulta e preenchimento de endereço por CEP

Os formulários de cadastro de candidato e empresa consultam a API ViaCEP diretamente pelo frontend quando o CEP brasileiro é informado. A aplicação valida o formato do CEP, trata casos de CEP não encontrado e falhas na consulta, e preenche automaticamente logradouro, bairro, cidade e estado.

Os campos de logradouro, bairro e cidade são exibidos durante o cadastro, mas não são persistidos. O perfil salva somente os dados de endereço já suportados pelo banco (país, estado e CEP) e consulta novamente a ViaCEP para exibir o endereço disponível. O número não é solicitado, pois não é fornecido pela API.

### Atualização - Integração experimental com o microserviço de cadastro

Foi explorada e testada a integração dos formulários de candidato e empresa com uma aplicação Gradle independente, localizada em `CadastroMicroService/`. O serviço foi implementado em Groovy, sem framework web, usando o servidor HTTP nativo do JDK, JSON do Groovy e JDBC.

O fluxo do frontend usa a Fetch API para enviar os dados como JSON. Apenas novos cadastros (`POST`) são direcionados ao microserviço na porta `8081`; as edições (`PUT`) continuam no backend principal, na porta `8080`:

| Perfil | Novo cadastro | Edição |
|---|---|---|
| Candidato | `POST http://localhost:8081/api/candidatos` | `PUT http://localhost:8080/api/candidatos` |
| Empresa | `POST http://localhost:8081/api/empresas` | `PUT http://localhost:8080/api/empresas` |

Para permitir as chamadas do navegador, o microserviço responde ao preflight `OPTIONS` e habilita CORS para a origem `http://localhost:5173` por padrão. Se o frontend iniciar em outra origem, configure `FRONTEND_ORIGIN` com o endereço exato exibido no navegador, incluindo esquema, host e porta.

O microserviço se conecta ao PostgreSQL existente em `jdbc:postgresql://localhost:5432/LinkeTinder_BD` por padrão. A URL pode ser substituída por `DB_URL`; as credenciais são lidas de `DB_USER` e `DB_PASSWORD`. Não foram criadas nem alteradas tabelas ou colunas. Além dos dados principais do perfil, o serviço grava as competências recebidas nas tabelas existentes `competencia`, `candidato_competencia` e `empresa_competencia`, na mesma transação do cadastro.

Para executar localmente, mantenha o backend principal e o frontend em execução e inicie o microserviço em outro terminal:

```bash
cd CadastroMicroService
export DB_USER='seu_usuario'
export DB_PASSWORD='sua_senha'
./gradlew run
```

Inicie o frontend pelo procedimento habitual, garantindo que sua origem seja a configurada em `FRONTEND_ORIGIN`. Os testes automatizados do microserviço podem ser executados com `cd CadastroMicroService && ./gradlew test`; eles usam repositórios e drivers de teste, sem inserir dados no PostgreSQL.

Na validação manual da integração, os cadastros de candidato e empresa foram enviados pelo frontend ao serviço e confirmados com sucesso. A edição de perfis continua no backend original. A integração é experimental e local; para outros ambientes, ajuste os endereços/portas e a origem CORS.

### Atualização - Validações Regex nos Formulários de Cadastro (Frontend)

Foi implementada validação com expressões regulares (Regex) em TypeScript nos formulários de cadastro de **candidato** e **empresa**, garantindo maior qualidade dos dados antes do envio ao servidor.

**Campos validados:**
- Nome: apenas letras e espaços, mínimo 2 caracteres
- E-mail: formato padrão com `@` e domínio
- CPF: exatamente 11 dígitos (aceita máscara)
- CNPJ: exatamente 14 dígitos (aceita máscara)
- Idade: número inteiro entre 18 e 120
- Estado e País: apenas letras e espaços
- Descrição: texto com pontuação básica, máximo 500 caracteres
- Competências/Tags: 1 a 10 itens, letras, números, espaços, hífens e ponto
- CEP: 8 dígitos (Brasil) ou formato genérico internacional

**Validação em tempo real:** os erros são exibidos abaixo de cada campo ao sair dele (blur) e limpos ao digitar novamente (input), com destaque visual na borda do campo.

**Campos preservados:** CEP (auto-completar ViaCEP/Correios), País e Estado (biblioteca `@countrystatecity/countries-browser`) mantêm seu comportamento original sem interferência da validação inline.

---

# Atualização: Arquitetura de Microsserviços

O backend do Linketinder foi atualizado para uma arquitetura composta por quatro microsserviços independentes, desenvolvidos com **Micronaut**, utilizando **Groovy**, **Gradle** e **PostgreSQL**.

Cada serviço possui uma responsabilidade específica:

| Microsserviço | Responsabilidade | Porta |
|---|---|---|
| `ms-cadastro` | Cadastro de candidatos e empresas. | 8085 |
| `ms-competencias` | Gerenciamento e associação de competências. | 8086 |
| `ms-vagas` | Cadastro, consulta, atualização e exclusão de vagas. | 8087 |
| `ms-curtidas-match` | Gerenciamento de curtidas e matches entre candidatos e empresas. | 8088 |

**Observação:** o perfil do recrutador não foi contemplado na migração para a arquitetura de microsserviços nesta etapa.

### Tecnologias utilizadas

- **Java e Groovy:** linguagens utilizadas no backend.
- **Micronaut:** framework para desenvolvimento dos microsserviços e APIs REST.
- **Gradle:** gerenciamento de dependências e execução dos projetos.
- **PostgreSQL:** banco de dados relacional.
- **Spock:** framework utilizado nos testes unitários, de API e de integração.

## Como executar os microsserviços

### Pré-requisitos

- Java instalado e configurado.
- PostgreSQL em execução.
- Banco de dados `LinkeTinder_BD` criado e configurado.
- Credenciais e conexão com o banco configuradas no `application.yml` de cada microsserviço.

### Inicialização

Cada microsserviço deve ser executado individualmente, em um terminal separado.

**1. ms-cadastro**
```bash
cd ms-cadastro
./gradlew run
```

**2. ms-competencias**
```bash
cd ms-competencias
./gradlew run
```

**3. ms-vagas**
```bash
cd ms-vagas
./gradlew run
```

**4. ms-curtidas-match**
```bash
cd ms-curtidas-match
./gradlew run
```

Após a inicialização, os serviços estarão disponíveis nas respectivas portas:

- Cadastro: `http://localhost:8085`
- Competências: `http://localhost:8086`
- Vagas: `http://localhost:8087`
- Curtidas e Matches: `http://localhost:8088`

### Execução dos testes

Para executar os testes de um microsserviço, acesse sua pasta e utilize:

```bash
./gradlew test
```

**Importante:** os quatro microsserviços precisam estar em execução para que todas as funcionalidades do frontend que dependem deles funcionem corretamente.

# Atualização - Microsserviço de envio automático de e-mails com Kafka

O backend foi estruturado em uma arquitetura de microsserviços desacoplados, combinando comunicação síncrona via APIs REST e comunicação assíncrona orientada a eventos para notificações automáticas por e-mail.

---

## Tecnologias Utilizadas

- **Linguagens:** Groovy e Java 21
- **Framework:** Micronaut
- **Mensageria:** Apache Kafka (modo KRaft)
- **Banco de Dados:** PostgreSQL
- **Envio de E-mails:** Micronaut Email (JavaMail / SMTP via Resend)
- **Build e Automação:** Gradle (multi-módulo)
- **Testes:** Spock Framework

---

## Arquitetura e Padrões Utilizados

- **Microsserviços:** Separação de domínios em serviços independentes (`ms-cadastro`, `ms-vagas` e `ms-emails`), permitindo evolução e execução isoladas.
- **Event-Driven Architecture (EDA):** Desacoplamento entre o cadastro de vagas e o disparo de notificações por meio de eventos publicados no Apache Kafka (tópico `linketinder.vagas.criadas`).
- **Arquitetura em Camadas e MVC:** Organização interna separando responsabilidades entre Controllers (exposição de endpoints REST/JSON), Models/Services (regras de negócio e integração) e Repositories/DAOs (persistência no PostgreSQL).
- **Injeção de Dependências (DI):** Gerenciamento de ciclo de vida de beans em tempo de compilação provido pelo Micronaut.
- **Externalized Configuration:** Isolamento de credenciais e parâmetros de ambiente (SMTP, portas e flags de simulação) em arquivos `.env` ignorados pelo controle de versão.
- **Isolamento de Falhas (Resiliência):** Tratamento individual de exceções durante o loop de disparo de e-mails, garantindo que uma falha em um destinatário específico não interrompa o envio para os demais candidatos.

---

## Módulos do Projeto

| Módulo | Porta Padrão | Responsabilidade |
| :--- | :--- | :--- |
| `ms-vagas` | `8087` | CRUD de vagas e publicação de eventos de criação no tópico Kafka `linketinder.vagas.criadas`. |
| `ms-emails` | `8088` | Consumo assíncrono dos eventos de novas vagas, consulta de candidatos no banco e envio de notificações via SMTP. |

---

## Fluxo de Notificação Orientado a Eventos

1. O frontend envia uma requisição HTTP `POST` (JSON) para o `ms-vagas` (`/api/vagas`).
2. O `ms-vagas` persiste a vaga no banco PostgreSQL (`LinkeTinder_BD`), publica uma mensagem com os dados da vaga (título, descrição, competências, local e data/hora de criação) no tópico `linketinder.vagas.criadas` do Kafka e encerra a requisição.
3. O `ms-emails` consome automaticamente a nova mensagem do tópico, consulta os e-mails cadastrados na tabela `candidato` do PostgreSQL e dispara uma notificação padronizada para cada participante via SMTP.

---

## Pré-requisitos

- Java JDK 21 ou superior
- PostgreSQL instalado e em execução (banco `LinkeTinder_BD` configurado)
- Apache Kafka 3.8.1+ (configurado em modo KRaft)
- Conta e API Key no Resend (ou servidor SMTP equivalente) para envios reais

---

## Como Executar o Projeto

### 1. Configurar variáveis de ambiente (`ms-emails`)

Na pasta `ms-emails`, crie um arquivo `.env` a partir do modelo `.env.example`:

```env
SMTP_HOST=smtp.resend.com
SMTP_PORT=587
SMTP_AUTH=true
SMTP_STARTTLS=true
SMTP_USER=resend
SMTP_PASSWORD=re_sua_api_key
EMAIL_FROM=onboarding@resend.dev
EMAIL_MODO_SIMULACAO=false
```

> Para testar apenas no console sem realizar disparos externos, defina `EMAIL_MODO_SIMULACAO=true`.

### 2. Iniciar o Apache Kafka

Inicie o broker Kafka em modo KRaft diretamente pela configuração de execução (**Run**) da IDE (IntelliJ IDEA):

1. Caso ainda não esteja cadastrado, acesse **Edit Configurations...** > **`+`** > **Shell Script**.
2. Defina o nome como `Kafka`, marque **Script text** e insira o comando de inicialização do broker:
   ```bash
   <caminho-do-kafka>/bin/kafka-server-start.sh <caminho-do-kafka>/config/kraft/server.properties
   ```
3. Selecione a configuração `Kafka` no seletor superior da IDE e clique em **Run** (`Shift + F10`).

### 3. Iniciar os Microsserviços

A partir da raiz do projeto, inicie cada microsserviço em uma aba separada do terminal:

```bash
# Microsserviço de Vagas (Produtor Kafka)
./gradlew :ms-vagas:run

# Microsserviço de E-mails (Consumidor Kafka)
./gradlew :ms-emails:run
```
## Atualização - Documentação das APIs (OpenAPI / Swagger)

A especificação unificada dos contratos RESTful públicos do Linketinder está disponível em:

- `docs/swagger/linketinder-openapi.yaml`

### Servidores e Portas Padrão

| Microsserviço | Porta Padrão | Base Path | Responsabilidade |
| :--- | :--- | :--- | :--- |
| `ms-cadastro` | `8085` | `/api` | Cadastro de candidatos e empresas |
| `ms-competencias` | `8086` | `/api/competencias` | CRUD de competências e vínculos com candidatos, empresas e vagas |
| `ms-vagas` | `8087` | `/api/vagas` | CRUD de vagas e publicação de eventos de nova vaga |
| `ms-curtidas-matches` | `8088` | `/api` | Registro e consulta de curtidas e matches |

> O microsserviço `ms-emails` opera exclusivamente de forma assíncrona via mensageria (consumo de eventos de novas vagas) e não expõe endpoints HTTP públicos.

### Como Visualizar e Testar

1. **Swagger Editor / Swagger UI:** Importe ou cole o conteúdo de `swagger/linketinder-openapi.yaml` em [editor.swagger.io](https://editor.swagger.io) para explorar os schemas e executar requisições diretamente contra os serviços locais.
2. **IntelliJ IDEA:** Abra a aba **Endpoints** (`View > Tool Windows > Endpoints`) para visualizar as rotas mapeadas e disparar chamadas pelo **HTTP Client** integrado.

## Atualização - Execução e Deploy com Docker

Toda a aplicação LinkeTinder (Frontend, Backend monolítico, microsserviços Micronaut, PostgreSQL, Apache Kafka e Mailpit) está containerizada e orquestrada via **Docker Compose**, permitindo subir o ambiente completo de forma isolada com um único comando.

### Pré-requisitos

* **Docker e Docker Compose:** Instalados e em execução na máquina (Docker Desktop no Windows/macOS/Linux ou Docker Engine com plugin Compose no Linux).
* **Git:** Para clonar o repositório.
* **Portas disponíveis:** `5173`, `8080`, `8085` a `8089`, `8025` e `5432` livres no sistema.

### Passo a Passo para Subir a Aplicação

1. **Clonar o repositório e acessar a pasta raiz:**
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd <PASTA_DO_PROJETO>
   ```

2. **Construir as imagens e iniciar todos os containers:**
   Na raiz do projeto (onde está o arquivo `docker-compose.yml`), execute:
   ```bash
   docker compose up -d --build
   ```
  * **Primeira execução:** O Docker baixará as imagens base, compilará o Backend, os microsserviços e o Frontend, e executará automaticamente os scripts SQL da pasta `BancoDeDados/` para criar as tabelas e popular os dados iniciais no PostgreSQL. Esse processo pode levar alguns minutos.

3. **Verificar se todos os serviços estão ativos:**
   ```bash
   docker compose ps
   ```
   Aguarde até que os containers apresentem o status `Up` (ou `healthy` no caso do banco de dados e mensageria).

### URLs e Portas dos Serviços

* **Frontend (Interface Web):** `http://localhost:5173`
* **Mailpit (Caixa de Entrada de E-mails de Teste):** `http://localhost:8025`
* **Backend Principal (Tomcat / Groovy):** `http://localhost:8080`
* **Microsserviço de Cadastro (`ms-cadastro`):** `http://localhost:8085`
* **Microsserviço de Competências (`ms-competencias`):** `http://localhost:8086`
* **Microsserviço de Vagas (`ms-vagas`):** `http://localhost:8087`
* **Microsserviço de Curtidas e Matches (`ms-curtidas-matches`):** `http://localhost:8088`
* **Microsserviço de E-mails (`ms-emails`):** `http://localhost:8089`
* **Banco de Dados PostgreSQL:** `localhost:5432` (Banco: `linketinder` | Usuário/Senha padrão: `postgres`)

### Dados Iniciais para Teste

O banco de dados já inicia populado com registros prontos para acesso imediato pela interface (`http://localhost:5173`), utilizando documentos sem pontuação:

* **Login como Candidato:** E-mail `sosmarques@hotmail.com` | CPF `12345678900`
* **Login como Empresa:** E-mail `vagastech@gmail.com` | CNPJ `98765432000111`
* **Validação de Mensageria (Kafka + E-mail):** Ao cadastrar uma nova vaga pelo sistema, o `ms-vagas` publica um evento no Apache Kafka e o `ms-emails` dispara automaticamente as notificações para os candidatos, que podem ser visualizadas em `http://localhost:8025`.

### Comandos Úteis de Manutenção

* **Acompanhar logs dos containers em tempo real:**
  ```bash
  docker compose logs -f
  ```
* **Parar a aplicação mantendo os dados cadastrados no banco:**
  ```bash
  docker compose down
  ```
* **Resetar completamente o banco de dados (apagar volumes e recriar a partir dos scripts SQL):**
  ```bash
  docker compose down -v && docker compose up -d
  ```
---

# Atualização - Automação de Testes com Jenkins


## Visão Geral
Este repositório contém a arquitetura de microsserviços do projeto LinkeTinder em Micronaut e a pipeline de Integração Contínua (CI) configurada com Jenkins para padronizar e automatizar a execução dos testes unitários e de integração, com geração automática de relatórios JUnit e notificações no Slack.

## Microsserviços Cobertos
- `ms-cadastro`
- `ms-vagas`
- `ms-competencias`
- `ms-emails`
- `ms-curtidas-matches`

## Tecnologias e Padrões Utilizados
- **CI/CD:** Jenkins (Declarative Pipeline via `Jenkinsfile`)
- **Containerização:** Docker e `Dockerfile.test` (execução isolada por microsserviço)
- **Backend e Testes:** Groovy, Micronaut, Gradle, Spock Framework e JUnit
- **Banco de Dados:** PostgreSQL 15 (`postgres:15-alpine`) provisionado dinamicamente com `LinkeTinder_BD.sql` e `Migracao_Recrutador.sql`
- **Relatórios e Notificações:** JUnit XML Reports no Jenkins e integração com Slack (`#testes_unitarios`)
- **Padrões:** Arquitetura de Microsserviços, Pipeline as Code, Infraestrutura Efêmera para Testes (provisionamento e limpeza automática via bloco `post`)

## Fluxo da Pipeline
1. **Preparar Banco de Dados:** Sobe um container PostgreSQL limpo, aguarda a disponibilidade do serviço e aplica o schema base (`LinkeTinder_BD.sql`) e a migração (`Migracao_Recrutador.sql`).
2. **Selecionar Microsserviço:** Permite rodar um microsserviço específico ou toda a suíte (`TODOS`) via parâmetro de build.
3. **Validar Ambiente Docker:** Verifica o socket e a integridade do Docker Engine.
4. **Executar Testes nos Containers:** Constrói a imagem de teste de cada microsserviço, executa `./gradlew test --rerun-tasks --no-daemon`, coleta os relatórios JUnit XML, publica o resultado no Jenkins e envia o resumo para o Slack.
5. **Post (Limpeza):** Remove automaticamente o container temporário do PostgreSQL ao final da execução.

## Como Executar

### Pré-requisitos
- Docker instalado e em execução
- Instância do Jenkins com acesso ao socket Docker e plugins Pipeline, Git, JUnit e Slack Notification configurados

### Passos no Jenkins
1. Crie um job do tipo **Pipeline** apontando para este repositório (Pipeline script from SCM) usando o arquivo `Jenkinsfile`.
2. Acesse **Build with Parameters**.
3. Selecione `TODOS` (ou o microsserviço desejado) no parâmetro `MICROSSERVICO`.
4. Clique em **Build** e acompanhe o progresso no Stage View e nos relatórios em **Test Result**.

👤 Autor

Sóstenes Marques Maciel

Projeto desenvolvido durante o programa Acelera ZG.