# 🚀 TinyRoute - Fullstack URL Shortener

Bem-vindo ao repositório central do **TinyRoute**, uma plataforma completa e moderna para encurtamento de URLs, gestão de links e rastreamento de cliques.

Este projeto foi desenvolvido com uma arquitetura Fullstack separada (Microsserviços/Client-Server) para garantir escalabilidade e separação de responsabilidades.

## 📂 Acesse os Códigos-Fonte

O código deste projeto está dividido em dois repositórios dedicados. Clique nos links abaixo para explorar o código, documentação e instruções de execução de cada camada:

### 🎨 [👉 Repositório do Frontend (Angular)]([https://github.com/SEU_USUARIO/tiny-route-frontend](https://github.com/PablineSantos/TinyRoute-Frontend))
Interface de usuário responsiva e dinâmica construída com **Angular 21**, Standalone Components, Signals e RxJS.

### ⚙️ [👉 Repositório do Backend (Java/Spring Boot)][(https://github.com/SEU_USUARIO/tiny-route-backend](https://github.com/PablineSantos/TinyRoute-Backend))
API RESTful robusta responsável pelas regras de negócio, geração de hashes, autenticação (JWT) e integração com banco de dados PostgreSQL.

---

## 🏛️ Visão Geral da Arquitetura

- **Client:** SPA (Single Page Application) em Angular que consome a API de forma assíncrona.
- **Server:** API REST em Spring Boot 3.x exposta na porta `8080`.
- **Banco de Dados:** PostgreSQL para persistência de usuários e links.
- **Segurança:** Rotas protegidas por JWT (JSON Web Tokens).
