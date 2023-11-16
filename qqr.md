Welcome to the BrieflyPlanningPoker wiki!

## Tech stack
O projeto é todo desenvolvido em Typescript/javascript. Usamos diversas bibliotecas e frameworks para facilitar o desenvolvimento.

* Frontend: Vue e Sass
* Backend (API): Express.js e Knex
* Banco de dados: PostgreSQL
* Testes: Jest

## Infraestrutura do projeto
Para hospedar nossa aplicação, vamos usar os serviços da AWS, de preferência os que pudermos usar pelo Free Tier.  
O projeto é separado em 3 partes: frontend, API e banco de dados.

### Frontend
O frontend ficará hospedado em um bucket S3 da AWS, por se tratar de uma mera camada de apresentação da aplicação.

### API
A API do projeto é a parte responsável por processar as requisições vindas do frontend e fazer a comunicação com o banco de dados.  
A API ficará em uma instância EC2 da AWS.  
Nota: é importante alocar um IP estático (ou um domínio) à essa instância, para que não precisemos atualizar o endereço da API no frontend toda vez que a instância tiver um novo IP associado. Para isso usaremos o AWS Elastic IP.

### Banco de dados
Usaremos uma instância PostgreSQL do Amazon RDS para hospedar nosso banco de dados.

