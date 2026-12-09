---
sidebar_position: 3
title: Regras de Negócio e Testes
description: Polimorfismo na bilhetagem, exceções personalizadas e cobertura de testes unitários com JUnit 5 e Mockito.
---

# Regras de Negócio e Testes

O Mobix foi construído aplicando os pilares da **Programação Orientada a Objetos** (abstração, herança, encapsulamento, interfaces, polimorfismo e Collections) aliados a testes unitários automatizados em todas as camadas.

## Polimorfismo na bilhetagem eletrônica

A hierarquia de cartões deriva da classe abstrata `Cartao`, que declara o método abstrato `calcularTarifa(double tarifaBase)`. Cada subclasse aplica sua própria regra de cobrança:

| Subclasse | Perfil | Regra de tarifa (`calcularTarifa`) |
| --- | --- | --- |
| `CartaoComum` | Passageiro comum | 100% da `tarifaBase` (tarifa integral) |
| `CartaoEstudante` | Estudante | 50% da `tarifaBase` (`tarifaBase * 0.5`) |
| `CartaoIdoso` | Terceira idade | `0.0` (isenção total / gratuidade) |

Na camada de negócio, `BilhetagemBO.processarEmbarque()` não precisa usar condicionais `if/else` por tipo de passageiro: basta invocar `cartao.calcularTarifa(tarifaBase)` e validar o saldo disponível:

```java title="src/main/java/mobix/bo/BilhetagemBO.java" {9,12-16}
public boolean processarEmbarque(int id, double tarifaBase) throws SaldoInsuficienteException {
    Cartao cartao = cartaoDao.buscarPorId(id);
    if (cartao == null) {
        System.out.println("[BilhetagemBO] Falha: Cartão ID " + id + " inválido ou inexistente.");
        return false;
    }

    // Cálculo polimórfico conforme a subclasse real do cartão
    double tarifaFinal = cartao.calcularTarifa(tarifaBase);

    // Validação de saldo antes do débito físico
    if (cartao.getSaldo() < tarifaFinal) {
        throw new SaldoInsuficienteException("Falha no embarque: Saldo insuficiente. " +
                "Tarifa para o perfil: R$ " + String.format("%.2f", tarifaFinal) +
                " | Saldo atual: R$ " + String.format("%.2f", cartao.getSaldo()));
    }

    cartao.debitar(tarifaFinal);
    return cartaoDao.atualizarSaldo(cartao);
}
```

:::note[Resolução polimórfica na persistência]
Ao ler um registro de `tb_cartao`, o método `CartaoDAO.buscarPorId()` inspeciona a coluna `tipo` e instancia automaticamente `CartaoComum`, `CartaoEstudante` ou `CartaoIdoso`. Veja os detalhes da tabela em [Modelo de Dados](./modelo-de-dados.md).
:::

## Exceções personalizadas

O projeto separa falhas de domínio de falhas de infraestrutura com duas exceções próprias no pacote `mobix.exception`:

- **`SaldoInsuficienteException` (checked — `extends Exception`):** lançada por `BilhetagemBO.processarEmbarque()` quando `saldo < tarifaFinal`, obrigando a camada `view` (`ValidadorView`) a tratar o bloqueio da catraca de forma explícita.
- **`PersistenciaException` (unchecked — `extends RuntimeException`):** encapsula `SQLException` nas classes DAO e em `ConnectionFactory`, mantendo as assinaturas da camada BO limpas e permitindo captura global no `MobixApp`.

## Cobertura de testes unitários

O projeto possui **125 testes unitários distribuídos em 26 classes**, escritos com **JUnit 5** e **Mockito** (incluindo `MockedStatic` para isolar chamadas à `ConnectionFactory` nos testes de DAO):

| Camada testada | Classes de teste | Quantidade de testes | Foco principal |
| --- | --- | --- | --- |
| **Model (`cartao`)** | 3 classes | 14 testes | Cálculo polimórfico, débito e validação de recargas inválidas |
| **BO (`BilhetagemBO`, `FrotaBO`)** | 2 classes | 32 testes | Regras de embarque, duplicidade de placa/rota e ativação de viagens |
| **DAO (`Cartao`, `Veiculo`, `Rota`, `Monitoramento`)** | 4 classes | 31 testes | CRUD JDBC, batch de paradas e conversão de `SQLException` em `PersistenciaException` |
| **View** | 17 classes | 43 testes | Fluxos de interação via `Scanner` e tratamento de entradas |
| **App (`MobixApp`)** | 1 classe | 5 testes | Navegação do menu principal e captura global de exceções |

Para executar toda a suíte localmente, rode `mvn test` na raiz do projeto `mobix` (veja os comandos completos em [Instalação](../guia-do-usuario/instalacao.mdx)).

## Navegação relacionada

- [Visão Geral da Arquitetura](./visao-geral.md)
- [Modelo de Dados](./modelo-de-dados.md)
- [Primeiros Passos](../guia-do-usuario/primeiros-passos.md)
