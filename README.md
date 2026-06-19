# Base de Dados — Gestão de uma Cadeia de Minimercados

Projeto académico desenvolvido no âmbito da Unidade Curricular de **Bases de Dados**, da Licenciatura em Ciências da Computação (Universidade do Minho), em 2020/2021.

Projeto realizado em grupo no âmbito académico:

- Bruna Micaela Rodrigues Araújo
- Filipe Matias Antas Viana
- João Ricardo Rodrigues Nogueira
- Marco Alexandre Félix de Lima
  
## Descrição

O projeto consiste no desenvolvimento completo de um sistema de base de dados relacional para a gestão de uma cadeia fictícia de minimercados — a **SuperPrice** — cobrindo desde o levantamento de requisitos até à implementação física em SQL.

O sistema permite gerir clientes, funcionários, faturação, produtos e localizações dos vários minimercados da cadeia, suportando consultas como:

- Histórico de compras por cliente
- Total gasto por cliente
- Faturas emitidas por funcionário
- Contactos e localização de clientes, funcionários e minimercados

## Tecnologias Utilizadas

- **MySQL** — sistema de gestão de base de dados
- **MySQL Workbench** — modelação e *forward engineering*

## Estrutura do Projeto

| Ficheiro | Descrição |
|---|---|
| `Script.sql` | Criação do schema e das tabelas (chaves primárias, estrangeiras e índices) |
| `PovoamentoMercearia.sql` | Povoamento da base de dados com dados de teste |
| `procedures.sql` | Stored procedures para as principais consultas do sistema |
| `runTabels.sql` | Script auxiliar para visualizar o conteúdo de todas as tabelas |
| `Mercado.mwb` | Modelo da base de dados (MySQL Workbench) |
| `Relatório.pdf` | Relatório técnico completo: requisitos, modelação conceptual (Diagrama ER), modelação lógica, normalização (1FN/2FN/3FN) e implementação física |
| `Apresentação.pdf` | Apresentação do projeto |

## Modelo de Dados

O sistema é composto por 13 entidades, incluindo `Cliente`, `Funcionário`, `MiniMercado`, `Fatura`, `Produto`, `Localização` e `ListaContactos`, relacionadas entre si para refletir o funcionamento real de uma cadeia de minimercados — desde a localização geográfica até ao histórico de faturação e produtos comprados.

O modelo lógico foi validado através das três primeiras formas normais (1FN, 2FN, 3FN), garantindo a integridade e a ausência de redundâncias desnecessárias.

## Como Executar

1. Ter o **MySQL** e o **MySQL Workbench** instalados
2. Correr os scripts pela seguinte ordem:

```sql
-- 1. Criar o schema e as tabelas
SOURCE Script.sql;

-- 2. Inserir os dados de teste
SOURCE PovoamentoMercearia.sql;

-- 3. Criar as stored procedures
SOURCE procedures.sql;
```

3. Correr `runTabels.sql` para visualizar os dados inseridos
