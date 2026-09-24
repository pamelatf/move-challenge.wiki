Esta página é **gerada por script** e não deve ser editada à mão. Ela é produzida por `scripts/gerar-mapa-automacao.js`, que lê os arquivos de teste do repositório e extrai de cada teste o identificador e as regras que ele cobre.

Quando um teste for criado ou renomeado, rode o script e publique a wiki de novo:

```
node scripts/gerar-mapa-automacao.js
```

## Resumo

| Tipo | Ferramenta | Testes |
|---|---|---|
| Unidade (`UNI`) | flutter_test | 32 |
| Widget (`WID`) | flutter_test | 14 |
| Regras do banco (`REG`) | Mocha e emulador do Firestore | 17 |
| Ponta a ponta (`E2E`) | Maestro em emulador Android | 4 |
| **Total** | | **67** |

## Cobertura por regra de negócio

Quantos testes de cada tipo exercitam cada regra. Um teste pode cobrir mais de uma regra.

| Regra | UNI | WID | REG | E2E | Total |
|---|---|---|---|---|---|
| RN1 | 2 | 2 | 1 | 2 | 7 |
| RN2 | 1 | 3 | 1 | 1 | 6 |
| RN3 | 8 | 1 | 0 | 1 | 10 |
| RN4 | 4 | 3 | 1 | 1 | 9 |
| RN5 | 4 | 3 | 2 | 0 | 9 |
| RN6 | 7 | 2 | 0 | 1 | 10 |
| RN7 | 4 | 4 | 0 | 2 | 10 |
| RN8 | 4 | 0 | 4 | 1 | 9 |
| RN9 | 0 | 1 | 10 | 0 | 11 |
| RN10 | 0 | 0 | 0 | 0 | **0** |

Regras sem nenhum teste automatizado: **RN10**. A cobertura delas depende dos casos e sessões manuais.

## Unidade

| ID | Regras | O que verifica | Arquivo |
|---|---|---|---|
| UNI-01 | RN5 | gera chave com zeros à esquerda | [`datas_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/datas_test.dart) |
| UNI-02 | RN3 | soma dias atravessando mês e ano | [`datas_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/datas_test.dart) |
| UNI-03 | RN6 | calcula primeiro e último dia do mês | [`datas_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/datas_test.dart) |
| UNI-04 | RN5 | escreve a data por extenso em português | [`datas_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/datas_test.dart) |
| UNI-05 | RN1 | sem marcações não pontua | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-06 | RN1 | treino e dia leve valem 1 ponto cada | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-07 | RN2 | treinar com alguém do desafio soma 1 ponto extra | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-08 | RN4 | coringa não pontua, mas mantém a sequência | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-09 | RN3 | bônus de 7, 14 e 30 dias seguidos | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-10 | RN3 | um dia sem marcação zera a sequência | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-11 | RN3, RN6 | filtra pontos e bônus pelo período, contando a sequência de antes | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-12 | RN5 | ignora marcações depois de hoje | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-13 | RN3 | conta a partir de hoje quando hoje já foi marcado | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-14 | RN3 | conta até ontem quando hoje ainda não foi marcado | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-15 | RN3 | é zero quando ontem e hoje estão vazios | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-16 | RN4 | só um coringa por mês | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-17 | RN4 | libera coringa em outro mês | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-18 | RN4, RN5 | permite editar o dia que já é coringa | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-19 | RN3 | indica a próxima sequência com bônus | [`pontuacao_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/pontuacao_test.dart) |
| UNI-20 | RN6 | ordena por pontos e inclui quem não marcou nada | [`ranking_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/ranking_test.dart) |
| UNI-21 | RN6 | no empate, vence a maior sequência atual | [`ranking_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/ranking_test.dart) |
| UNI-22 | RN6 | no empate total, usa ordem alfabética | [`ranking_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/ranking_test.dart) |
| UNI-23 | RN6 | período do mês ignora meses anteriores; total considera tudo | [`ranking_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/ranking_test.dart) |
| UNI-24 | RN6 | gera texto para compartilhar no grupo | [`ranking_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/ranking_test.dart) |
| UNI-25 | RN8 | gera códigos válidos de 6 caracteres | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-26 | RN8 | recusa caracteres que se confundem | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-27 | RN8 | normaliza o que a pessoa digitou | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-28 | RN7 | e-mail | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-29 | RN7 | senha nova precisa de 6 caracteres | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-30 | RN7 | confirmação de senha | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-31 | RN7 | nome obrigatório e com limite | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |
| UNI-32 | RN8 | código | [`codigo_e_validacoes_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/domain/codigo_e_validacoes_test.dart) |

## Widget

| ID | Regras | O que verifica | Arquivo |
|---|---|---|---|
| WID-01 | RN1, RN2, RN4 | mostra o mês e descreve o status de cada dia | [`activity_calendar_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/activity_calendar_test.dart) |
| WID-02 | RN5 | permite tocar em dias passados e bloqueia dias futuros | [`activity_calendar_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/activity_calendar_test.dart) |
| WID-03 | RN9 | sem callback o calendário fica somente leitura | [`activity_calendar_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/activity_calendar_test.dart) |
| WID-04 | RN1, RN2 | mostra a data e só libera salvar após escolher | [`marcacao_sheet_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/marcacao_sheet_test.dart) |
| WID-05 | RN4 | coringa já usado no mês fica indisponível | [`marcacao_sheet_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/marcacao_sheet_test.dart) |
| WID-06 | RN2, RN4 | ao escolher coringa, treinar com alguém fica desabilitado | [`marcacao_sheet_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/marcacao_sheet_test.dart) |
| WID-07 | RN5 | desmarcar não aparece para um dia sem marcação | [`marcacao_sheet_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/marcacao_sheet_test.dart) |
| WID-08 | RN5 | desmarcar devolve o pedido de remoção | [`marcacao_sheet_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/marcacao_sheet_test.dart) |
| WID-09 | RN7 | valida campos vazios sem chamar o login | [`login_screen_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/login_screen_test.dart) |
| WID-10 | RN7 | mostra a mensagem quando o login falha | [`login_screen_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/login_screen_test.dart) |
| WID-11 | RN7 | envia o e-mail digitado quando os dados são válidos | [`login_screen_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/login_screen_test.dart) |
| WID-12 | RN6 | mostra posição, pontos, detalhes e destaca você | [`ranking_lane_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/ranking_lane_test.dart) |
| WID-13 | RN3, RN6 | sem bônus, não mostra o texto de bônus | [`ranking_lane_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget/ranking_lane_test.dart) |
| WID-14 | RN7 | tela de boas-vindas mostra o nome do app e as ações | [`widget_test.dart`](https://github.com/pamelatf/move-challenge/blob/main/test/widget_test.dart) |

## Regras do banco

| ID | Regras | O que verifica | Arquivo |
|---|---|---|---|
| REG-01 | RN9 | participante marca o próprio dia | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-02 | RN9 | participante não marca o dia de outra pessoa | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-03 | RN5, RN9 | o id do documento precisa combinar com a pessoa e a data | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-04 | RN1 | recusa tipo de atividade desconhecido | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-05 | RN2, RN4 | recusa coringa marcado como treino com alguém | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-06 | RN9 | quem não participa não marca dias | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-07 | RN9 | participante não apaga a marcação de outra pessoa | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-08 | RN5 | participante apaga a própria marcação | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-09 | RN9 | participante lê o desafio e as marcações do grupo | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-10 | RN9 | quem não participa não lê o desafio | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-11 | RN9 | sem login não lê nada | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-12 | RN8 | quem está logado consulta um código | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-13 | RN8 | código existente não pode ser sobrescrito | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-14 | RN8 | código com formato inválido é recusado | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-15 | RN8 | pessoa entra no desafio com o próprio usuário | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-16 | RN9 | ninguém inclui outra pessoa no desafio | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |
| REG-17 | RN9 | perfil só pode ser lido pela própria pessoa | [`regras.test.js`](https://github.com/pamelatf/move-challenge/blob/main/firestore-tests/test/regras.test.js) |

## Ponta a ponta

| ID | Regras | O que verifica | Arquivo |
|---|---|---|---|
| E2E-01 | RN7, RN8 | Cadastro de conta e criação de desafio até a tela principal | [`E2E-01-cadastro-e-desafio.yaml`](https://github.com/pamelatf/move-challenge/blob/main/.maestro/E2E-01-cadastro-e-desafio.yaml) |
| E2E-02 | RN1, RN6 | Marcação do dia de hoje e reflexo nos pontos e no ranking | [`E2E-02-marcar-dia.yaml`](https://github.com/pamelatf/move-challenge/blob/main/.maestro/E2E-02-marcar-dia.yaml) |
| E2E-03 | RN7 | Login com senha incorreta exibe mensagem clara e não entra | [`E2E-03-login-invalido.yaml`](https://github.com/pamelatf/move-challenge/blob/main/.maestro/E2E-03-login-invalido.yaml) |
| E2E-04 | RN1, RN2, RN3, RN4 | A tela de Regras declara a pontuação que o app aplica | [`E2E-04-regras.yaml`](https://github.com/pamelatf/move-challenge/blob/main/.maestro/E2E-04-regras.yaml) |
