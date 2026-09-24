Esta wiki documenta o trabalho de teste sobre o **Move Challenge**, um aplicativo de desafio de atividade física em grupo. Ela vive no repositório [`pamelatf/move-challenge`](https://github.com/pamelatf/move-challenge), onde o app, as regras de segurança do banco e a suíte automatizada moram lado a lado.

O projeto é pessoal. Nasceu de um desafio real entre amigas, que antes era controlado em conversa de grupo, e virou um app Android e web construído com Flutter e Firebase, com apoio de IA na programação. As regras, o design e toda a estratégia de teste são meus. Aqui o papel é o de quem testa, documenta e reporta: os defeitos encontrados ficam registrados, não corrigidos por atalho.

## O repositório

| Pasta | Papel |
|---|---|
| `lib/domain/` | Regras de negócio puras: pontuação, sequências, ranking, datas e validações |
| `lib/data/` | Contratos de acesso a dados e a implementação com Firebase |
| `lib/ui/` | Tema, componentes e telas |
| `test/` | Testes de unidade e de widget, em `flutter_test` |
| `firestore.rules` | Regras de segurança do banco |
| `firestore-tests/` | Testes das regras no emulador do Firestore, em Mocha |
| `.maestro/` | Testes de ponta a ponta em Maestro, executados em emulador Android |
| `docs/testes/` | Documentação de teste no formato da ISO/IEC/IEEE 29119-3 |
| `scripts/` | Scripts que cadastram as issues de teste e geram o mapa da automação |

## Índice

| Página | O que responde |
|---|---|
| [01 · Visão do app](01-Vis%C3%A3o-do-app) | O que o app faz, do que ele é feito e como gerar uma cópia |
| [02 · Telas e dados](02-Telas-e-dados) | Quais telas existem, como se ligam e como os dados ficam no banco |
| [03 · Regras de negócio](03-Regras-de-neg%C3%B3cio) | O que o app decide, o que a tela de Regras promete e o que ninguém definiu |
| [04 · Testes automatizados](04-Testes-automatizados) | Como a suíte automatizada está organizada e o que já está coberto |
| [05 · CI](05-CI) | O workflow do GitHub Actions e como ler uma execução vermelha |
| [06 · Plano de testes](06-Plano-de-testes) | Escopo, estratégia, riscos e critérios, no formato da ISO/IEC/IEEE 29119-3 |
| [07 · Casos de teste](07-Casos-de-teste) | Os casos roteirizados de regressão |
| [08 · Sessões exploratórias](08-Sess%C3%B5es-explorat%C3%B3rias) | Os charters das sessões de teste exploratório |
| [09 · Defeitos encontrados](09-Defeitos-encontrados) | Os defeitos abertos durante a execução |
| [10 · Backlog de melhorias](10-Backlog-de-melhorias) | As melhorias sugeridas a partir dos testes |
| [11 · Mapa da automação](11-Mapa-da-automa%C3%A7%C3%A3o) | Cada teste automatizado, com identificador, tipo e regra coberta |

## Como as páginas se conectam

As páginas **01, 02 e 03** descrevem o alvo: o que é o app e como ele deveria se comportar. A 03 separa o que foi decidido do que a tela de Regras promete, porque é nessa diferença que moram as lacunas.

A página **06** transforma o alvo em estratégia. Por ser um app de uso diário, com pontuação e ranking, a estratégia combina dois tipos de teste: casos roteirizados (página **07**) para o que precisa ser repetido igual a cada versão, e sessões exploratórias (página **08**) para investigar o que não cabe em roteiro, como relógio, conexão instável e uso simultâneo.

As páginas **04, 05 e 11** mostram o que a automação já cobre, como ela roda sozinha a cada push e qual regra cada teste exercita. A 11 é gerada por script a partir dos próprios arquivos de teste. As páginas **09 e 10** registram o que a execução encontrou.

```
01 · o app        ─┐
02 · telas e dados ├─→  06 · plano  ─→  07 · casos     ─┐
03 · as regras    ─┘                    08 · sessões   ─┴─→  09 · defeitos e 10 · melhorias
                                        04 · suíte  ─→  05 · CI  ─→  11 · mapa
```

## Onde o andamento é acompanhado

Cada caso, sessão, defeito e melhoria é uma issue do repositório, com etiquetas de tipo, prioridade e severidade. O andamento fica no Project **Move Challenge: Testes**, com o fluxo `A fazer → Em execução → Bloqueado → Aguardando correção → Reteste → Concluído`.
