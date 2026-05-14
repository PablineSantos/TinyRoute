# 🚀 TinyRoute - Fullstack URL Shortener Ecosystem

O **TinyRoute** é uma plataforma corporativa para encurtamento de URLs, gestão de links e rastreamento de métricas de engajamento em tempo real. 

Este repositório serve como o núcleo (Showcase) do projeto, documentando a arquitetura global de um sistema desenvolvido sob os princípios de **Clean Code**, **Separação de Responsabilidades (Client-Server)** e **Design de APIs RESTful**.

---

## 📂 Ecossistema e Códigos-Fonte

O sistema foi modularizado em dois repositórios isolados para garantir escalabilidade independente. Acesse a documentação técnica, instruções de execução e o código-fonte de cada camada:

### 🎨 [👉 Frontend: Angular SPA](https://github.com/PablineSantos/TinyRoute-Frontend)
Interface de usuário altamente reativa e responsiva.
* **Arquitetura:** Angular 21 com *Standalone Components* (sem NgModules).
* **Gestão de Estado:** Utilização do novo padrão **Signals** para controle reativo de sessão e dados da UI.
* **Segurança:** Implementação de `AuthInterceptor` para injeção automática de JWT e `AuthGuard` para proteção de rotas privadas.
* **UI/UX:** Design fluído com CSS nativo (Grid/Flexbox) e feedback em tempo real com `ngx-toastr`.

### ⚙️ [👉 Backend: Spring Boot API](https://github.com/PablineSantos/TinyRoute-Backend)
Motor de regras de negócio, geração de hashes e persistência.
* **Arquitetura:** Padrão MVC em Camadas (Controllers, Services, Repositories).
* **Segurança:** Spring Security com filtros customizados (`JwtAuthenticationFilter`) e senhas com hash BCrypt.
* **Isolamento de Dados:** Padrão DTO rigoroso (Requests/Responses) para não expor entidades do banco de dados (ex: `ShortUrlResponse`).
* **Tratamento de Exceções:** Implementação de um `@ControllerAdvice` (`GlobalExceptionHandler`) para padronização de erros HTTP (ex: 404 para URL não encontrada, 403 para limites excedidos).

---

## ⚙️ Funcionalidades Avançadas do Sistema

A plataforma vai além do encurtamento simples, oferecendo um controle granular sobre cada link gerado:

- 🔗 **Motor de Encurtamento (Algoritmo Base62):** Geração de hashes alfanuméricos randômicos de 6 caracteres com sistema anti-colisão no banco de dados.
- 🔤 **Aliases Personalizados:** Suporte para nomes customizados na URL final.
- 🚦 **Redirecionamento Inteligente (HTTP 302):** Resolução rápida de links com validação síncrona de regras de negócio:
  - **Validação de Validade (`expiresAt`):** Bloqueio de redirecionamento caso o link tenha passado da data de expiração.
  - **Limite de Cliques (`maxClicks`):** Interrupção do acesso ao atingir a cota estipulada pelo criador.
- 📊 **Rastreamento de Métricas:** Incremento seguro e em tempo real da contagem de cliques a cada redirecionamento validado.

---

## 🏛️ Stack Tecnológica

O ecossistema baseia-se em tecnologias consolidadas no mercado corporativo:

| Camada | Tecnologia Principal | Bibliotecas e Padrões Aplicados |
| :--- | :--- | :--- |
| **Frontend** | Angular 21 | TypeScript, Signals, RxJS, Interceptors, Guards |
| **Backend** | Java 21 | Spring Boot 4, Spring Data JPA, Spring Security, JWT, Lombok |
| **Database** | PostgreSQL | Relacionamento 1:N (Users -> URLs), Hibernate (DDL Update) |

---
Desenvolvido por **Pabline Santos** 🚀
