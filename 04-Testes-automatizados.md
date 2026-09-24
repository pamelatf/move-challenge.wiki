A suíte automatizada cobre o que pode ser verificado sem um aparelho real. Ela é a base da pirâmide: rápida, repetível e executada a cada push.

## Organização

| Arquivo | Tipo | Testes | O que verifica |
|---|---|---|---|
| `test/domain/datas_test.dart` | Unidade | 4 | Datas no formato do app, viradas de mês e ano, textos por extenso |
| `test/domain/pontuacao_test.dart` | Unidade | 15 | Pontos, bônus, sequência, coringa e próxima meta |
| `test/domain/ranking_test.dart` | Unidade | 5 | Ordenação, desempate, períodos e texto para compartilhar |
| `test/domain/codigo_e_validacoes_test.dart` | Unidade | 8 | Código de convite e validações de formulário |
| `test/widget/activity_calendar_test.dart` | Widget | 3 | Status por dia, acessibilidade e bloqueio de dias futuros |
| `test/widget/marcacao_sheet_test.dart` | Widget | 5 | Folha de marcação, coringa indisponível e desmarcar |
| `test/widget/login_screen_test.dart` | Widget | 3 | Validação e mensagens de erro do login |
| `test/widget/ranking_lane_test.dart` | Widget | 2 | Linha do ranking e destaque da própria pessoa |
| `test/widget_test.dart` | Widget | 1 | Tela de boas-vindas |
| `firestore-tests/test/regras.test.js` | Regras do banco | 17 | Quem lê e quem escreve cada documento |

Total: **46 testes Flutter** e **17 testes das regras de segurança**.

## Como executar

```
flutter test
```

Para as regras do banco, com Java 21 instalado:

```
cd firestore-tests
npm install
npm run test:emulador
```

## O que a automação não cobre

Os testes de widget simulam a tela de um celular em memória, sem aparelho, sem rede e sem Firebase. Ficam de fora, e por isso vão para os testes manuais: o app instalado em Android real, a sincronização entre dois aparelhos, o comportamento sem internet, a virada de dia pelo relógio e a percepção de quem usa.

Um exemplo de valor da suíte: na primeira compilação, um teste de widget falhou porque os três botões da folha de marcação não cabiam na largura de um celular comum quando o dia já estava marcado. O layout foi corrigido antes de qualquer pessoa instalar o app.

## Para onde ir agora

- Como a suíte roda sozinha: [05 · CI](05-CI).
