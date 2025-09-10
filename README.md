
# Nova Drive DW — Airflow + Snowflake + dbt

Este repositório implementa um pipeline de dados de ponta a ponta para transferir dados do banco OLTP PostgreSQL da Nova Drive ([novadrivemotors.com.br](https://www.novadrivemotors.com.br/)) para um Data Warehouse no Snowflake, utilizando Apache Airflow para orquestração e dbt para transformações e documentação.


---
![Diagrama da solução](images/Visual%20do%20Projeto.png)

## Visão Geral

- **Objetivo:** Construir uma base analítica confiável e incremental a partir do banco operacional (OLTP), permitindo análises detalhadas de vendas por período, veículo, vendedor e concessionária.
- **Stack Tecnológica:**  
  - **Orquestração:** Airflow  
  - **Data Warehouse:** Snowflake  
  - **Transformações:** dbt  
  - **Fonte:** PostgreSQL  
  - **Execução Local:** Docker

---

## Arquitetura

- **Camada Operacional:** PostgreSQL (sistema vivo de vendas da Nova Drive)
- **Orquestração:** Airflow em containers Docker (VM Linux via VMware)
- **Camada Analítica:** Snowflake (separação de compute/storage, escalabilidade)
- **Transformações:** dbt (staging → dimensões → fato), testes e documentação


**Imagens do projeto:**
![DAG no Airflow](images/DAG%20Airflow.png)
![Lineage no dbt](images/Lineage%20DBT.png)

---

## Como Reproduzir Localmente

**1. Subir Airflow via Docker**
- Ajuste o arquivo [`infra/docker/compose.example.yml`](infra/docker/compose.example.yml) conforme seu ambiente.
- Execute:
  ```sh
  docker compose up -d
  ```
- Crie as conexões no Airflow UI:
  - `postgres` (PostgreSQL fonte)
  - `snowflake` (conta, warehouse, database, schema, role)

**2. Configurar Snowflake**
- Crie o `WAREHOUSE`, `DATABASE` e `SCHEMA` para o projeto.

**3. Configurar dbt**
- Copie `dbt/profiles.example.yml` para `~/.dbt/profiles.yml` e preencha as credenciais do Snowflake.
- Execute:
  ```sh
  cd dbt
  dbt deps
  dbt run
  dbt test
  dbt docs generate
  ```

**4. Executar a DAG**
- Coloque [`Airflow/dags/postgres_to_snowflake.py`](Airflow/dags/postgres_to_snowflake.py) na pasta de DAGs do Airflow.
- Habilite a DAG `postgres_to_snowflake` e execute manualmente ou aguarde o agendamento.

**5. Dashboard**
- Conecte Looker Studio, Power BI ou Tableau ao Snowflake para visualizar as análises de vendas.

---

## Pipeline — Etapas

1. **Extração incremental (Airflow):**
   - Para cada tabela da fonte (`veiculos`, `estados`, `cidades`, `concessionarias`, `vendedores`, `clientes`, `vendas`), a DAG obtém o `MAX(ID_*)` no destino e busca apenas registros com ID maior na origem.

2. **Carga no Snowflake:**
   - Inserts parametrizados realizam a ingestão incremental, reduzindo custo e tempo.

3. **Transformações no dbt:**
   - Camada `staging`: padronização de nomes e tipos.
   - Camada `dim_*`: modelagem das dimensões (cidades, estados, veículos, vendedores, clientes, concessionárias).
   - `fct_vendas`: centralização de métricas e chaves para análises.
   - `analise_*`: visões analíticas prontas para consumo.

4. **Testes e Documentação:**
   - Testes de `not_null` e `unique` garantem qualidade.
   - Documentação gerada com `dbt docs`.

5. **Visualização:**
   - Dashboards no Looker Studio, Power BI ou Tableau (análises por período, veículo, vendedor e concessionária).

---

## Vantagens do Pipeline OLTP → DW

- **Desacoplamento:** Consulta analítica não impacta o sistema operacional.
- **Desempenho Analítico:** Snowflake escala recursos conforme demanda.
- **Governança e Qualidade:** dbt adiciona testes, documentação e linhagem.
- **Incrementalidade:** Processamento apenas dos dados novos (deltas).
- **Escalabilidade:** Múltiplos clusters evitam contenção entre cargas e consultas.

---

## Código Principal da DAG

Veja o código da DAG em [`Airflow/dags/postgres_to_snowflake.py`](Airflow/dags/postgres_to_snowflake.py).

