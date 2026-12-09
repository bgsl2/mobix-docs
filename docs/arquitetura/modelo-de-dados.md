---
sidebar_position: 2
title: Modelo de Dados
description: Esquema relacional PostgreSQL com as 5 tabelas do Mobix e conexão JDBC via ConnectionFactory.
---

# Modelo de Dados

O Mobix persiste seus dados em um banco **PostgreSQL 15** executado no container `mobix-postgres` (veja como subir o container em [Instalação](../guia-do-usuario/instalacao.mdx)). O script DDL fica em `src/main/resources/script.sql` e define cinco tabelas no schema `public`.

## Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    TB_VEICULO {
        varchar placa PK
        int capacidade
        varchar tipo
    }
    TB_CARTAO {
        int id PK
        numeric saldo
        varchar titular
        varchar tipo
    }
    TB_ROTA {
        int id PK
        varchar nome_linha
        varchar status
        varchar horario_estimado
    }
    TB_PARADA_ROTA {
        int id PK
        int id_rota FK
        varchar nome_parada
        int ordem
    }
    TB_MONITORAMENTO {
        int id PK
        int viagem_id FK
        varchar status
        varchar horario
    }

    TB_ROTA ||--o{ TB_PARADA_ROTA : "possui paradas"
    TB_ROTA ||--o{ TB_MONITORAMENTO : "registra telemetria"
```

## Detalhamento das tabelas

### `tb_veiculo`

Armazena os veículos cadastrados na frota, identificados de forma única pela placa.

| Coluna | Tipo | Restrição | Descrição |
| --- | --- | --- | --- |
| `placa` | `VARCHAR(10)` | `PRIMARY KEY` | Placa única do veículo |
| `capacidade` | `INT` | `NOT NULL` | Lotação máxima de passageiros |
| `tipo` | `VARCHAR(50)` | `NOT NULL` | Categoria operacional (ex.: `Articulado`, `Padron`) |

### `tb_cartao`

Armazena os cartões de transporte emitidos e seus respectivos saldos.

| Coluna | Tipo | Restrição | Descrição |
| --- | --- | --- | --- |
| `id` | `INT` | `PRIMARY KEY` | Identificador do cartão |
| `saldo` | `NUMERIC(10,2)` | `NOT NULL DEFAULT 0.00` | Saldo financeiro disponível |
| `titular` | `VARCHAR(100)` | `NOT NULL` | Nome completo do titular |
| `tipo` | `VARCHAR(30)` | `NOT NULL` | Subclasse concreta (`CartaoComum`, `CartaoEstudante` ou `CartaoIdoso`) |

### `tb_rota`

Representa as linhas de transporte e seu estado logístico atual.

| Coluna | Tipo | Restrição | Descrição |
| --- | --- | --- | --- |
| `id` | `INT` | `PRIMARY KEY` | Código único da rota |
| `nome_linha` | `VARCHAR(100)` | `NOT NULL` | Nome comercial da linha |
| `status` | `VARCHAR(30)` | `NOT NULL DEFAULT 'ATIVADA'` | Estado operacional (`ATIVADA`, `EM_CURSO`, `ATRASADO`) |
| `horario_estimado` | `VARCHAR(10)` | Opcional | Previsão de partida ou chegada |

### `tb_parada_rota`

Compõe o itinerário ordenado de uma rota (`List<ParadaRotaVO>` em memória).

| Coluna | Tipo | Restrição | Descrição |
| --- | --- | --- | --- |
| `id` | `INT` | `PRIMARY KEY` | Identificador do ponto de parada |
| `id_rota` | `INT` | `FK → tb_rota(id) ON DELETE CASCADE` | Rota à qual a parada pertence |
| `nome_parada` | `VARCHAR(150)` | `NOT NULL` | Nome ou localização do ponto |
| `ordem` | `INT` | `NOT NULL` | Posição sequencial no trajeto |

### `tb_monitoramento`

Registra o histórico telemétrico enviado pelo módulo de bordo (GPS).

| Coluna | Tipo | Restrição | Descrição |
| --- | --- | --- | --- |
| `id` | `INT` | `PRIMARY KEY` | Identificador do evento de monitoramento |
| `viagem_id` | `INT` | `FK → tb_rota(id) ON DELETE CASCADE` | Rota/viagem monitorada |
| `status` | `VARCHAR(30)` | `NOT NULL` | Condição reportada (`EM_HORARIO`, `ATRASADO`) |
| `horario` | `VARCHAR(10)` | `NOT NULL` | Horário do registro telemétrico |

:::danger[Cuidado com exclusões em cascata]
As tabelas `tb_parada_rota` e `tb_monitoramento` possuem `ON DELETE CASCADE` vinculado a `tb_rota(id)`. Excluir uma rota remove permanentemente todas as suas paradas cadastradas e todo o histórico de monitoramento associado.
:::

## Conexão JDBC (`ConnectionFactory`)

Todas as classes DAO (`VeiculoDAO`, `CartaoDAO`, `RotaDAO` e `MonitoramentoDAO`) obtêm conexões por meio da fábrica centralizada `ConnectionFactory`, que converte erros de driver ou `SQLException` em `PersistenciaException`:

```java title="src/main/java/mobix/dao/ConnectionFactory.java" {3-5,11-12}
public class ConnectionFactory {

    private static final String URL = "jdbc:postgresql://localhost:5432/mobix";
    private static final String USER = "mobix";
    private static final String PASSWORD = "mobix";

    private ConnectionFactory() {}

    public static Connection getConnection() {
        try {
            Class.forName("org.postgresql.Driver");
            return DriverManager.getConnection(URL, USER, PASSWORD);
        } catch (ClassNotFoundException | SQLException e) {
            throw new mobix.exception.PersistenciaException(
                    "Erro ao conectar ao PostgreSQL na porta 5432.", e);
        }
    }
}
```

Continue em [Regras de Negócio e Testes](./regras-e-testes.md) para ver como a camada BO consome esses dados e como as regras são validadas por testes unitários, ou volte para a [Visão Geral da Arquitetura](./visao-geral.md).
