# Desafio de Projeto: Integração de Dados com SQL Azure e Transformação com Power BI

# Visão Geral

Este projeto tem como objetivo integrar uma base de dados hospedada no SQL da Azure ao Power BI, realizar transformações nos dados e preparar o modelo para análises futuras. A base utilizada está disponível no GitHub e foi conectada, tratada e visualizada por meio do Power BI.

---

# Etapas Realizadas

# 1. Instância SQL na Azure
- Criação da instância SQL via portal Azure.
- Configuração de regras de firewall para acesso externo.
- Conexão ao banco via Cloud Shell e SQL Workbench.

# 2. Importação da Base de Dados
- Base obtida via GitHub.
- Criação das tabelas e inserção dos dados via script SQL.

# 3. Integração com Power BI
- Conexão direta ao SQL na Azure.
- Importação das tabelas para o Power BI.

---

# Transformações Realizadas no Power BI

- Correção de cabeçalhos e tipos de dados.
- Conversão de valores monetários para tipo `double`.
- Tratamento de valores nulos:
  - `Super_ssn` nulo indica gerente.
  - Verificação de colaboradores e departamentos sem gerente.
  - Preenchimento de lacunas conforme premissas do desafio.
- Verificação de horas atribuídas aos projetos.
- Separação de colunas complexas.

---

# Mesclas e Junções

- Employee + Department: junção para associar colaboradores aos seus departamentos.
- Employee + Gerente: junção para obter os nomes dos gerentes.
  - Realizada via Power BI ou SQL.  
  - Query utilizada:

```sql
SELECT e.Fname, e.Lname, d.Dname, m.Fname AS GerenteNome, m.Lname AS GerenteSobrenome
FROM employee e
JOIN department d ON e.Dno = d.Dnumber
LEFT JOIN employee m ON e.Super_ssn = m.Ssn;
```

- Mescla de `Nome` e `Sobrenome` em uma única coluna `NomeCompleto`.
- Mescla de `Departamento` e `Localização` para criar chave única `DepartamentoLocal`.

> Justificativa: a mescla preserva a estrutura original e permite criar uma dimensão única para o modelo estrela.

---

# Agregações e Limpeza

- Agrupamento de colaboradores por gerente.
- Eliminação de colunas desnecessárias em todas as tabelas.

---

# Considerações Finais

- Todas as transformações foram realizadas no Power BI utilizando Power Query.
- O modelo está preparado para futura conversão em modelo estrela.
- O projeto demonstra domínio em integração de dados, limpeza e modelagem para BI.

---

# Desafio_DIO_Modulo_3
