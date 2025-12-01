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

## 4. Por que esta Arquitetura?

### Decisão Orientada ao Negócio

A escolha do **Domain-Driven Design (DDD)** combinado com **Arquitetura Limpa** foi feita com base na natureza de negócio do projeto:

#### O Problema de Negócio

O sistema de controle de salas do Biopark Educação lida com **regras de negócio complexas e em constante evolução**:

- Cálculo de necessidade de salas baseado em projeção de alunos
- Aplicação de taxas de evasão que variam ao longo do tempo
- Classificação de salas por capacidade (Pequena, Média, Grande)
- Projeção de turmas futuras baseada em padrões históricos

Essas regras são **centrais para o valor do sistema** e tendem a mudar conforme a instituição cresce e adapta suas políticas.

#### Por que DDD Faz Sentido para Este Negócio

| Característica do Negócio | Solução Arquitetural |
|---------------------------|---------------------|
| Regras de negócio complexas que mudam frequentemente | Camada de domínio isolada que pode evoluir independentemente |
| Necessidade de refletir a linguagem do negócio no código | Linguagem Ubíqua - código usa os mesmos termos que os especialistas do domínio |
| Múltiplos pontos de entrada (API, futuras integrações) | Clean Architecture permite diferentes interfaces para o mesmo núcleo de negócio |
| Sistema de longo prazo com manutenção contínua | Camadas desacopladas facilitam mudanças sem efeitos colaterais |

#### Benefícios Práticos para o Biopark

1. **Alinhamento com o Negócio**: A estrutura do código espelha como a instituição pensa sobre o problema (Cursos, Turmas, Salas, Parâmetros)

2. **Adaptabilidade**: Quando as regras de cálculo de evasão mudarem, apenas a camada de domínio é modificada - sem impactar banco de dados ou API

3. **Clareza para Novos Desenvolvedores**: Um novo membro da equipe consegue entender o negócio lendo o código da camada de domínio

4. **Evolução Segura**: Adicionar novas funcionalidades (ex: gestão de laboratórios) segue o mesmo padrão, com risco mínimo para funcionalidades existentes

### Visão Geral da Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                      Mundo Externo                          │
│              (Clientes da API, Interface Web)               │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  Camada de Apresentação                     │
│            (Controllers, DTOs, Validação)                   │
│         "Como nos comunicamos com o exterior"               │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                   Camada de Aplicação                       │
│                     (Casos de Uso)                          │
│              "O que o sistema pode fazer"                   │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    Camada de Domínio                        │
│        (Entidades, Regras de Negócio, Serviços)             │
│       "O coração do negócio - POR QUE ele faz"              │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                 Camada de Infraestrutura                    │
│          (Banco de Dados, Serviços Externos, APIs)          │
│            "Detalhes técnicos de implementação"             │
└─────────────────────────────────────────────────────────────┘
```

### Estrutura de um Módulo

Cada módulo de negócio segue o mesmo padrão:

```
modules/users/
├── domain/           # Núcleo do negócio - regras e entidades
├── application/      # Casos de uso - operações do sistema
├── infrastructure/   # Implementações técnicas
└── presentation/     # Interface externa (HTTP)
```

Esta estrutura reflete a **separação entre "o que o negócio precisa" e "como implementamos tecnicamente"**.

## 5. Relação com os Requisitos de Negócio

| Requisito de Negócio | Como a Arquitetura Suporta |
|---------------------|---------------------------|
| Calcular necessidade futura de salas | `CalculateRoomRequirementsUseCase` encapsula toda a lógica de projeção |
| Gerenciar cursos e turmas | Módulos dedicados com fronteiras claras |
| Aplicar parâmetros configuráveis | Entidade `CalculationParameters` isolada no domínio |
| Expandir para novos campi (futuro) | Arquitetura modular permite escalar horizontalmente |

## 6. Princípios SOLID

O projeto implementa todos os princípios SOLID para garantir qualidade e manutenibilidade do código:

- **S** - Responsabilidade Única: Cada UseCase tem uma única responsabilidade
- **O** - Aberto/Fechado: Interfaces permitem extensão sem modificação
- **L** - Substituição de Liskov: Implementações são intercambiáveis
- **I** - Segregação de Interfaces: Interfaces pequenas e focadas
- **D** - Inversão de Dependência: Dependemos de abstrações, não de implementações

> Para exemplos detalhados de cada princípio, consulte a seção "Princípios SOLID Aplicados" no [README principal](../README.md).