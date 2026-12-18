# DSVendas

Aplicação web completa que mostra os resultados de vendas de uma equipe: uma tabela paginada com as vendas e gráficos com o total vendido e a taxa de sucesso de cada vendedor.

## O que aprendi

- **Back-end:** API REST com Spring Boot (Java 11), Spring Data JPA, DTOs, paginação e consultas JPQL que agrupam as vendas por vendedor.
- **Banco de dados:** H2 em memória para testes e PostgreSQL para desenvolvimento e produção, separados por perfis de configuração.
- **Front-end:** React 17 com TypeScript, componentes, rotas (React Router), chamadas à API com Axios, gráficos de barra e de rosca com ApexCharts e layout com Bootstrap.

## Como rodar

Back-end (usa o banco H2 em memória, já com dados de exemplo):

```bash
cd backend
./mvnw spring-boot:run
```

Front-end (precisa do Node.js e do Yarn):

```bash
cd frontend
yarn install
yarn start
```

O front-end abre em http://localhost:3000 e usa a API em http://localhost:8080.
