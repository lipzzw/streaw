# 🎬 Streaw

**Streaw** é uma aplicação web full-stack de catálogo e análise de filmes, desenvolvida com um visual moderno em **dark mode + glassmorphism** inspirado na experiência do Spotify. A plataforma consome a API do **TMDB** em tempo real, permite gerenciar uma lista personalizada de filmes (**Minha Lista**) e exibe um dashboard interativo com métricas visuais.

---

## ✨ Funcionalidades

- **Catálogo em Tempo Real:** Busca e listagem de filmes integradas à API do **TMDB** (pôsteres, sinopses, datas de lançamento e avaliações).
- **Minha Lista (CRUD completo):** Adicione, visualize e remova filmes da sua lista pessoal com persistência em banco de dados **PostgreSQL**.
- **Dashboard Analítico:** Visualização de dados cinematográficos com **Chart.js**:
  - Gráfico de rosca (*Doughnut*) por **gêneros**.
  - Gráfico de barras por **ano de lançamento**.
  - Gráfico de barras por **faixa de avaliação**.
- **Interface Glassmorphism:** Layout responsivo inspirado no Spotify, com barra lateral em cápsula (*capsule sidebar*) e painel de detalhes retrátil à direita.

---

## 🛠️ Tecnologias e Ferramentas

### Backend (Java & Ecossistema Spring)
- **Java** (21 / 25)
- **Spring Boot**
- **Spring Web** (`spring-boot-starter-web`) — Construção da API REST e comunicação HTTP com o TMDB.
- **Spring Data JPA / Hibernate** (`spring-boot-starter-data-jpa`) — Mapeamento objeto-relacional (ORM) e persistência dos dados.
- **PostgreSQL Driver** (`postgresql`) — Driver JDBC para conexão com o banco de dados.
- **Spring Boot Validation** (`spring-boot-starter-validation`) — Validação de dados e requisições.
- **Spring Boot DevTools** (`spring-boot-devtools`) — Recarregamento automático durante o desenvolvimento.
- **Maven** — Gerenciamento de dependências e build do projeto (`pom.xml`).
- **TMDB API** — Fonte externa de dados e pôsteres de filmes.

### Frontend
- **HTML5 & CSS3** (Glassmorphism / Dark Mode)
- **JavaScript (ES6+)**
- **Bootstrap**
- **Chart.js**

### Deploy & Infraestrutura
- **Docker** (`Dockerfile` multi-stage com `eclipse-temurin` e cache de dependências Maven)
- **Render** (Web Service + Banco de dados PostgreSQL `Database-Streaw`)

---

## 📂 Estrutura do Projeto

```text
streaw/
├── src/
│   ├── main/
│   │   ├── java/       # Controllers, Services, Models e Repositories (Spring Boot)
│   │   └── resources/  # application.properties e arquivos estáticos (HTML/CSS/JS)
├── Dockerfile          # Configuração de build e execução em container
├── pom.xml             # Dependências e configuração Maven
└── README.md
```

---

## 🚀 Como Executar Localmente

### Pré-requisitos
- **Java 21+**
- **Maven**
- **PostgreSQL**
- Uma chave de API gratuita do [TMDB](https://www.themoviedb.org/)

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/lipzzw/streaw.git
   cd streaw
   ```

2. **Configure as variáveis de ambiente / banco de dados:**
   No arquivo `src/main/resources/application.properties` (ou via variáveis de ambiente), configure a conexão com o PostgreSQL e a sua chave do TMDB:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/streaw
   spring.datasource.username=seu_usuario
   spring.datasource.password=sua_senha

   tmdb.api.key=SUA_CHAVE_TMDB
   ```

3. **Execute a aplicação:**
   Pela interface da sua IDE (ex.: VS Code) ou via Maven:
   ```bash
   ./mvnw spring-boot:run
   ```

4. **Acesse no navegador:**
   ```text
   http://localhost:8080
   ```

---

## 🌐 Deploy

O projeto está empacotado com **Docker** e implantado no **Render**, tanto para o servidor Spring Boot quanto para a instância gerenciada do PostgreSQL.

---

## 👨‍💻 Autor

Desenvolvido por **Luiz Felipe Aquino (Lipe)**  
- GitHub: [@lipzzw](https://github.com/lipzzw)