# Banco de Dados Relacional — Gerenciamento de Museu

Projeto em SQL focado na modelagem relacional, criação de tabelas, integridade referencial, carga de dados iniciais e consultas analíticas para o gerenciamento operacional e de acervo de um museu.

## Objetivo do Projeto

Estruturar um banco de dados relacional capaz de controlar o acervo artístico (pinturas e esculturas), os artistas responsáveis, a distribuição física das obras nos salões de exposição e a escala de turnos e alocações dos funcionários.

## Estrutura do Banco de Dados

O modelo é composto por 8 tabelas interligadas por chaves primárias (`PRIMARY KEY`) e chaves estrangeiras (`FOREIGN KEY`):

* **AUTORES:** Cadastro dos artistas (`CODIGO`, `NOME`, `NACIONALIDADE`).
* **SALOES:** Espaços de exposição do museu (`NUMERO`, `ANDAR`, `AREA`).
* **OBRAS:** Registro geral das peças expostas (`CODIGO`, `TITULO`, `ANO`, `SALAO`, `AUTOR`).
* **PINTURAS:** Especialização de obras com informações de `ESTILO` e `AREA`.
* **ESCULTURAS:** Especialização de obras com informações de `MATERIAL`, `PESO` e `ALTURA`.
* **TURNOS:** Turnos de trabalho (`M` - Manhã, `T` - Tarde, `N` - Noite).
* **FUNCIONARIOS:** Dados da equipe (`CPF`, `NOME`, `SALARIO`, `TURNO`, `FUNCAO`).
* **ALOCACOES:** Controle de horários (`HORA_ENTRADA`, `HORA_SAIDA`) de cada funcionário por salão.

## Funcionalidades e Consultas Implementadas

O script `MUSEU_841314d5bb.sql` inclui:
1. **DDL (Data Definition Language):** Criação das tabelas e adição das restrições de integridade (`ALTER TABLE ... ADD FOREIGN KEY`).
2. **DML (Data Manipulation Language):** População inicial das tabelas com obras de artistas como Pablo Picasso e Salvador Dalí, além de registros de equipe e alocações.
3. **DQL (Data Query Language):** Consultas utilizando:
   * Seleção e projeção simples (`SELECT`)
   * Operações aritméticas e aliases de colunas (`AS`)
   * Concatenação de strings (`||`)
   * Funções de agregação (`AVG`, `COUNT`, `MAX`, `MIN`)

## Como Executar

1. Abra seu SGBD relacional de preferência (PostgreSQL, SQLite, Oracle ou MySQL com ajustes de sintaxe de concatenação).
2. Crie um novo banco de dados (ex.: `museu_db`).
3. Execute o arquivo `.sql` disponível neste repositório para criar as tabelas, inserir os registros e visualizar o resultado das consultas.
