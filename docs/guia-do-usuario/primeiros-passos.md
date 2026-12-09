---
sidebar_position: 2
title: Primeiros Passos
description: Guia prático de navegação no menu principal, perfis de uso e operação do Mobix.
---

# Primeiros Passos

![Logo do sistema Mobix](/img/logo-horizontal.png)

O **Mobix** centraliza a gestão de transporte público urbano em uma interface de console interativa organizada por módulos: **Frota e Rotas**, **Bilhetagem Eletrônica** e **Monitoramento / Painel Informativo**.

Antes de começar, garanta que o ambiente foi configurado conforme o guia de [Instalação](./instalacao.mdx).

## Atores do sistema

Cada operação disponível no menu atende a um papel específico no ecossistema de transporte:

| Ator | Responsabilidades no Mobix |
| --- | --- |
| **Administrador** | Cadastra, consulta, atualiza e exclui veículos, rotas e cartões; realiza recargas de saldo. |
| **Motorista** | Informa a rota e a placa do veículo no painel de bordo para iniciar viagens (`EM_CURSO`). |
| **Módulo de Bordo (GPS / Catraca)** | Valida embarques por aproximação do cartão e transmite status logístico e horário estimado. |
| **Passageiro** | Consulta saldo do cartão, embarca pela catraca eletrônica e acompanha o letreiro digital do terminal. |

## Menu principal (`MobixApp`)

Ao executar `mvn spring-boot:run`, o hub central exibe 16 opções numéricas:

| Opção | Módulo | Ação |
| --- | --- | --- |
| `1` | Veículo | Cadastrar novo veículo (`placa`, `capacidade`, `tipo`) |
| `2` | Veículo | Buscar ou listar veículos cadastrados |
| `3` | Veículo | Atualizar capacidade e tipo de um veículo |
| `4` | Veículo | Excluir veículo da frota |
| `5` | Rota | Cadastrar nova rota/linha |
| `6` | Rota | Buscar ou listar rotas cadastradas |
| `7` | Rota | Atualizar nome, status e horário estimado da rota |
| `8` | Rota | Excluir rota/linha |
| `9` | Cartão | Emitir novo cartão (`Comum`, `Estudante` ou `Idoso`) |
| `10` | Cartão | Consultar dados e saldo do cartão por ID |
| `11` | Cartão | Recarregar saldo do cartão |
| `12` | Cartão | Cancelar/excluir cartão |
| `13` | Operação | Iniciar ordem de viagem no Painel de Bordo (`EM_CURSO`) |
| `14` | Operação | Validar embarque na Catraca Eletrônica |
| `15` | Telemetria | Transmitir sinal de bordo (status GPS e novo horário estimado) |
| `16` | Painel | Exibir letreiro digital do terminal (loop automático de partidas) |
| `0` | Sistema | Encerrar a aplicação |

:::tip[Dica]
Dentro de qualquer tela de cadastro ou consulta, você pode digitar `0` para cancelar a ação atual e retornar imediatamente ao menu principal.
:::

## Roteiro rápido de operação

Para testar o ciclo completo do Mobix pela primeira vez, execute esta sequência no menu:

1. **Cadastre um veículo (opção `1`):** informe uma placa única (ex.: `ABC1D23`), capacidade e tipo (ex.: `Articulado`). O sistema valida duplicidades automaticamente.
2. **Cadastre uma rota (opção `5`):** informe o ID numérico, nome da linha (ex.: `Centro - Benedito Bentes`), status inicial e horário estimado.
3. **Emita um cartão (opção `9`) e faça uma recarga (opção `11`):** escolha o perfil do passageiro (`CartaoComum`, `CartaoEstudante` ou `CartaoIdoso`) e adicione saldo.
4. **Inicie a viagem (opção `13`):** associe o ID da rota à placa do veículo cadastrado — o status da rota passa para `EM_CURSO`.
5. **Valide um embarque (opção `14`):** informe o ID do cartão e a tarifa base. O valor descontado varia conforme o tipo do cartão.
6. **Acompanhe o painel (opção `16`):** visualize a tabela de próximas partidas das rotas em curso, atualizada em ciclos automáticos no terminal.

## Saiba mais

- Para entender como o sistema é dividido em camadas, leia a [Visão Geral da Arquitetura](../arquitetura/visao-geral.md).
- Para conhecer as regras de cálculo de tarifa e tratamento de exceções, consulte [Regras de Negócio e Testes](../arquitetura/regras-e-testes.md).
