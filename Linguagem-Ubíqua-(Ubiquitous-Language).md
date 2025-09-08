# Linguagem Ubíqua do Projeto

Este documento é o dicionário compartilhado para o projeto, usado por desenvolvedores e stakeholders para garantir uma comunicação clara e consistente.

---

* **Bloco**: A edificação (prédio) que contém um conjunto de Salas.

* **Sala**: O local físico para atividades dentro de um **Bloco**. Possui um **Tipo** ('Sala de Aula', 'Laboratório'), um **Tamanho** (P, M, G) e uma capacidade.

* **Laboratório**: Uma **demanda ou requisito** de um Curso por um tipo específico de sala de pesquisa ou prática.

* **Curso**: O programa educacional que serve como um contêiner para suas turmas.

* **Período**: O **semestre** letivo (ex: 2026/1).

* **Turno**: O período do dia em que uma turma ocorre (Manhã, Tarde, Noite).

* **Turma**: Um grupo de alunos de um **Curso** para um **Período** e **Turno** específicos.

* **Alocação de Sala**: O ato de vincular uma **Turma** a uma **Sala** específica em um determinado **Período** e **Turno**.

* **Parâmetro de Cálculo**: Um valor configurável no sistema (como o Índice de Evasão ou m² por aluno) usado nos cálculos de projeção.

* **Projeção de Salas**: O cálculo que prevê a quantidade de Salas necessárias para futuros Períodos.