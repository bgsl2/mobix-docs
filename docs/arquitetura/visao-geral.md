---
sidebar_position: 1
title: Visão Geral da Arquitetura
description: Arquitetura em camadas (VIEW, BO, DAO, VO), stack tecnológica e fluxos do sistema Mobix.
---

# Visão Geral da Arquitetura

O **Mobix** adota uma arquitetura em **quatro camadas rígidas** (`VIEW → BO → DAO` com transporte de dados por `VO`/Model), garantindo isolamento entre a interface de console, as regras de negócio e o acesso ao PostgreSQL.

## Fluxo entre camadas

```mermaid
flowchart LR
    U[Ator no Console] --> V[Camada VIEW\nMobixApp e Views]
    V -->|VOs e Models| B[Camada BO\nFrotaBO, BilhetagemBO, PainelBO]
    B -->|VOs e Models| D[Camada DAO\nJDBC puro]
    D --> C[ConnectionFactory]
    C -->|Porta 5432| DB[(PostgreSQL 15\nContainer Docker)]
```

| Camada | Pacote | Responsabilidade principal |
| --- | --- | --- |
| **VIEW** | `mobix.view` | Captura entradas via `Scanner`, formata saídas ANSI (`ConsolePrinter`) e delega ações para os BOs. |
| **BO** | `mobix.bo` | Centraliza validações, cálculo polimórfico de tarifas, controle de duplicidades e orquestração da persistência. |
| **DAO** | `mobix.dao` | Executa comandos SQL via **JDBC puro** (`PreparedStatement`), usando `ConnectionFactory`, e mapeia `ResultSet` para objetos Java. |
| **Model / VO** | `mobix.model.*` | Entidades e objetos de valor (`Cartao`, `VeiculoVO`, `RotaVO`, `ParadaRotaVO`, `Usuario`) que trafegam entre camadas. |

:::info[Separação de responsabilidades]
As classes da camada `view` nunca acessam `dao` ou `ConnectionFactory` diretamente. Toda operação de negócio passa pelos serviços anotados com `@Service` na camada `bo`, que recebem os repositórios (`@Repository`) por injeção de dependência no construtor.
:::

## Stack tecnológica

| Contexto | Tecnologia | Papel no projeto |
| --- | --- | --- |
| **Linguagem** | Java 17 (LTS) | Tipagem forte, herança, polimorfismo e Collections |
| **Framework** | Spring Boot 3.2.5 | Injeção de dependências (`@Service`, `@Repository`, `@Autowired`) |
| **Banco de Dados** | PostgreSQL 15 + JDBC | Persistência relacional com controle manual de SQL |
| **Infraestrutura** | Docker Compose | Padronização do ambiente de banco (`mobix-postgres`) |
| **Build e Testes** | Maven 3.9, JUnit 5 e Mockito | Compilação automatizada e 125 testes unitários isolados |

## Exemplo de fluxo: validação de embarque

O diagrama abaixo mostra como a validação de um cartão na catraca percorre todas as camadas, aplicando o cálculo polimórfico de tarifa:

```mermaid
sequenceDiagram
    actor MOD as Módulo de Bordo
    participant VV as ValidadorView
    participant BBO as BilhetagemBO
    participant CDA as CartaoDAO
    participant CAR as Cartao (Polimórfico)
    participant BD as PostgreSQL

    MOD ->> VV: Aproximar cartão (ID)
    VV ->> BBO: processarEmbarque(id, tarifaBase)
    BBO ->> CDA: buscarPorId(id)
    CDA ->> BD: SELECT * FROM tb_cartao WHERE id = ?
    BD -->> CDA: Registro do cartão
    CDA -->> BBO: Instância concreta de Cartao
    BBO ->> CAR: calcularTarifa(tarifaBase)
    CAR -->> BBO: Tarifa final com desconto

    alt Saldo insuficiente
        BBO -->> VV: lança SaldoInsuficienteException
        VV -->> MOD: Exibe alerta de saldo insuficiente
    else Saldo suficiente
        BBO ->> CAR: debitar(tarifaFinal)
        BBO ->> CDA: atualizarSaldo(cartao)
        CDA ->> BD: UPDATE tb_cartao SET saldo = ? WHERE id = ?
        BD -->> CDA: Confirmação
        CDA -->> BBO: true
        BBO -->> VV: true
        VV -->> MOD: Catraca liberada
    end
```

## Organização dos pacotes

```text
src/main/java/mobix/
├── MobixApp.java         # Ponto de entrada e menu com 16 opções
├── bo/                   # BilhetagemBO, FrotaBO, PainelBO
├── dao/                  # ConnectionFactory, CartaoDAO, VeiculoDAO, RotaDAO, MonitoramentoDAO
├── exception/            # SaldoInsuficienteException, PersistenciaException
├── interfaces/           # Autenticavel
├── model/
│   ├── cartao/           # Cartao (abstract), CartaoComum, CartaoEstudante, CartaoIdoso
│   ├── frota/            # VeiculoVO, RotaVO, ParadaRotaVO
│   └── usuario/          # Usuario (abstract), Administrador, Motorista
└── view/                 # ConsolePrinter + 17 views de console
```

## Próximas leituras

- Veja o esquema relacional completo em [Modelo de Dados](./modelo-de-dados.md).
- Explore o polimorfismo, exceções próprias e cobertura de testes em [Regras de Negócio e Testes](./regras-e-testes.md).
- Relembre como operar o menu em [Primeiros Passos](../guia-do-usuario/primeiros-passos.md).
