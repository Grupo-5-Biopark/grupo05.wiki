# Histórias de Usuário - MVP

Este documento descreve as funcionalidades essenciais para o Produto Mínimo Viável (MVP). As histórias foram atualizadas para usar papéis de usuário e incluir cenários de teste detalhados.

---

### 1. Configurar Variáveis do Sistema

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero editar as **variáveis de cálculo** (como o **Índice de Evasão**), para que as previsões do sistema sejam precisas.

**Critérios de Aceite**:
* **Cenário 1: Atualizando uma variável com sucesso**
    * **Dado que** estou na página de 'Configuração do Sistema'.
    * **Quando** eu insiro um novo valor válido (ex: "8.0") no campo 'Índice de Evasão' e clico em 'Salvar'.
    * **Então** devo ver uma mensagem de sucesso, e o novo valor deve ser usado em todos os cálculos futuros.

* **Cenário 2: Tentativa de inserir um valor inválido**
    * **Dado que** estou na página de 'Configuração do Sistema'.
    * **Quando** eu insiro um valor não numérico (ex: "abc") no campo 'Índice de Evasão' e clico em 'Salvar'.
    * **Então** devo ver uma mensagem de erro, e o valor original deve ser mantido.

---

### 2. Criar um Novo Curso

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero criar novos **Cursos**, definindo suas **Vagas Autorizadas** iniciais e o **Turno**, para que eu possa estabelecer a capacidade oficial de cada programa.

**Critérios de Aceite**:
* **Cenário 1: Tentativa de criar um curso com nome e turno duplicados**
    * **Dado que** já existe um curso com o nome "ADS" para o **Turno** da Manhã.
    * **Quando** eu tento criar um novo curso com o nome "ADS" também para o **Turno** da Manhã.
    * **Então** devo ver uma mensagem de erro indicando que o curso já existe para aquele turno, e o curso não é criado.

* **Cenário 2: Criando um curso com o mesmo nome mas em turno diferente**
    * **Dado que** já existe um curso com o nome "ADS" para o **Turno** da Manhã.
    * **Quando** eu crio um novo curso com o nome "ADS" para o **Turno** da Noite.
    * **Então** o novo curso é criado com sucesso e aparece na lista de cursos.

---

### 3. Atualizar Vagas Autorizadas de um Curso

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero atualizar o número de **Vagas Autorizadas** de um curso existente, para que o sistema reflita a nova capacidade anual liberada pelo MEC.

**Critérios de Aceite**:
* **Cenário 1: Atualizando o número de vagas com sucesso**
    * **Dado que** o curso "ADS - Manhã" tem 40 **Vagas Autorizadas**.
    * **Quando** eu edito o curso e altero o número de **Vagas Autorizadas** para 50 e salvo.
    * **Então** o curso "ADS - Manhã" passa a ter 50 **Vagas Autorizadas** para o próximo período de ingresso.

* **Cenário 2: Tentativa de reduzir as vagas abaixo do número já utilizado**
    * **Dado que** o curso "ADS - Manhã" já possui 35 **Alunos Matriculados** para o ano corrente.
    * **Quando** eu tento alterar o número de **Vagas Autorizadas** para 30.
    * **Então** devo ver uma mensagem de erro, pois o valor é menor que o número de alunos já matriculados.

**Nota:** No futuro, o comportamento de erro neste cenário pode ser alterado para um aviso (`warning`). Para o MVP, a ação será bloqueada com um erro.

---

### 4. Adicionar Nova Turma com Alunos Matriculados

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero adicionar uma nova **Turma** com o número real de **Alunos Matriculados**, para que eu possa fornecer a base para sua previsão específica.

**Critérios de Aceite**:
* **Cenário 1: Adicionando uma nova turma com sucesso**
    * **Dado que** o curso "ADS - Manhã" tem 40 **Vagas Autorizadas** disponíveis para o ano.
    * **Quando** eu adiciono uma nova turma com 35 **Alunos Matriculados**.
    * **Então** a nova turma é criada, e a previsão para essa turma começará com 35 alunos.

* **Cenário 2: Tentativa de exceder as vagas autorizadas**
    * **Dado que** o curso "ADS - Manhã" tem um saldo restante de 5 **Vagas Autorizadas** para o ano.
    * **Quando** eu tento adicionar uma nova turma com 10 **Alunos Matriculados**.
    * **Então** devo ver uma mensagem de erro, e a turma não é criada.

**Nota:** No futuro, o comportamento de erro neste cenário pode ser alterado para um aviso (`warning`). Para o MVP, a ação será bloqueada com um erro.

---

### 5. Visualizar o Dashboard de Previsões

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero visualizar um **dashboard** com um resumo dos alunos e salas, para que eu possa ter uma visão geral rápida da previsão.

**Critérios de Aceite**:
* **Cenário 1: Visualizando o dashboard com dados**
    * **Dado que** existem cursos e turmas cadastrados.
    * **Quando** a página do dashboard carrega.
    * **Então** devo ver resumos visuais (gráficos ou tabelas) do total de alunos e salas necessárias.

* **Cenário 2: Visualizando o dashboard sem dados**
    * **Dado que** nenhum curso foi cadastrado ainda.
    * **Quando** a página do dashboard carrega.
    * **Então** devo ver uma mensagem indicando que não há dados para exibir.

---

### 6. Gerar uma Previsão Detalhada

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero gerar uma **previsão semestre a semestre**, para que eu possa ver a projeção detalhada para os próximos anos.

**Critérios de Aceite**:
* **Cenário 1: Gerando uma nova previsão com sucesso**
    * **Dado que** estou na página de geração de previsão e os parâmetros de cálculo estão configurados.
    * **Quando** eu clico no botão 'Gerar Previsão'.
    * **Então** o sistema exibe uma tabela detalhada das necessidades projetadas de alunos e salas.

* **Cenário 2: Tentativa de gerar previsão sem parâmetros configurados**
    * **Dado que** o 'Índice de Evasão' não foi configurado.
    * **Quando** eu clico no botão 'Gerar Previsão'.
    * **Então** devo ver uma mensagem de aviso solicitando a configuração dos parâmetros necessários.

---

### 7. Exportar Previsão para Planilha

**História de Usuário**:
> Como uma **Coordenadora de Planejamento**, eu quero exportar os dados da previsão, para que eu possa **compartilhá-los com outras partes interessadas**.

**Critérios de Aceite**:
* **Cenário 1: Exportando uma previsão gerada com sucesso**
    * **Dado que** tenho uma previsão gerada exibida na tela.
    * **Quando** eu clico no botão 'Exportar para Planilha'.
    * **Então** um arquivo de planilha (.xlsx) é baixado contendo os dados detalhados da previsão.

* **Cenário 2: Tentativa de exportar sem ter uma previsão gerada**
    * **Dado que** não gerei uma previsão ainda.
    * **Quando** eu clico no botão 'Exportar para Planilha'.
    * **Então** o botão deve estar desabilitado ou devo ver uma mensagem informando que preciso gerar uma previsão primeiro.