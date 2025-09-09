# Visão Arquitetural (Architectural Vision)

Este documento descreve a arquitetura e as tecnologias escolhidas para o projeto **Controle de Salas Biopark**.

## 1. Padrão Arquitetural

O projeto seguirá os princípios do **Domain-Driven Design (DDD)** combinado com a **Arquitetura Limpa (Clean Architecture)**. Isso isolará a lógica de negócio principal (`domain`) das preocupações de aplicação (`application`) e da infraestrutura externa (`infrastructure`), como o banco de dados e a API.

## 2. Pilha de Tecnologias (Tech Stack)

* **Frontend**: Next.js (Web - Desktop)
* **Backend**: NestJS (Servidor)
* **Banco de Dados**: PostgreSQL
* **Containerização**: Docker

## 3. Estrutura do Backend

O diretório `server` será organizado nas seguintes camadas:

* **/domain**: O núcleo do sistema, contendo os agregados, entidades e a lógica de negócio. Não depende de nenhuma outra camada.
* **/application**: Orquestra os casos de uso (User Stories), conectando a infraestrutura ao domínio.
* **/infrastructure**: Contém os detalhes de implementação, como os controllers da API, acesso ao banco de dados e outros serviços externos.