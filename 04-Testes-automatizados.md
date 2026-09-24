A suíte automatizada tem quatro camadas, da base ao topo da pirâmide: unidade, widget, regras do banco e ponta a ponta. Todas rodam a cada push, e cada teste traz no nome um identificador e as regras que cobre, por exemplo `UNI-06 [RN1] treino e dia leve valem 1 ponto cada`. É esse padrão que permite gerar o [Mapa da automação](11-Mapa-da-automa%C3%A7%C3%A3o) por script.

| Prefixo | Camada | Ferramenta |
|---|---|---|
| `UNI` | Unidade | `flutter_test` |
| `WID` | Widget | `flutter_test` |
| `REG` | Regras do banco | Mocha e emulador do Firestore |
| `E2E` | Ponta a ponta | Maestro em emulador Android |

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
| `.maestro/E2E-*.yaml` | Ponta a ponta | 4 | Cadastro, criação de desafio, marcação, ranking, login inválido e tela de Regras |

Total: **46 testes Flutter**, **17 testes das regras de segurança** e **4 fluxos de ponta a ponta**.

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

Os fluxos de ponta a ponta precisam de um emulador Android e dos emuladores do Firebase. Localmente:

```
firebase emulators:start --only auth,firestore --project move-challenge-b5aa8
flutter build apk --debug --dart-define=USE_FIREBASE_EMULATORS=true
adb install build/app/outputs/flutter-apk/app-debug.apk
maestro test .maestro
```

## Por que os testes de ponta a ponta usam os emuladores do Firebase

Com a opção `USE_FIREBASE_EMULATORS`, o app se conecta a um Firebase local, e não ao projeto real. Cada execução começa com o banco vazio, as contas de teste não se misturam com as das participantes e as regras de segurança aplicadas são as do próprio repositório. Cada fluxo cria a sua conta com um e-mail único, o que torna os fluxos independentes entre si.

## O que a automação não cobre

Os testes de widget simulam a tela de um celular em memória, sem aparelho, sem rede e sem Firebase. Ficam de fora, e por isso vão para os testes manuais: o app instalado em Android real, a sincronização entre dois aparelhos, o comportamento sem internet, a virada de dia pelo relógio e a percepção de quem usa.

Um exemplo de valor da suíte: na primeira compilação, um teste de widget falhou porque os três botões da folha de marcação não cabiam na largura de um celular comum quando o dia já estava marcado. O layout foi corrigido antes de qualquer pessoa instalar o app.

O mapa da automação também revelou uma lacuna: a **RN10** (sair do desafio apaga os dias e remove do ranking) não tem nenhum teste automatizado. Hoje, ela depende do CT-12 e da sessão S08. Os fluxos de ponta a ponta também passam pelo caminho do [#16](https://github.com/pamelatf/move-challenge/issues/16); se algum deles falhar com a mensagem "Não foi possível abrir o desafio", a falha é evidência desse defeito, e não do teste.

## Para onde ir agora

- Como a suíte roda sozinha: [05 · CI](05-CI).
- Qual regra cada teste cobre: [11 · Mapa da automação](11-Mapa-da-automa%C3%A7%C3%A3o).
