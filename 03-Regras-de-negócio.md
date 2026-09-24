O que o app decide, onde isso está declarado para quem usa, e o que ainda ninguém definiu.

## Regras decididas

| ID | Regra |
|---|---|
| RN1 | Dia de treino ou dia leve vale 1 ponto. |
| RN2 | Treino com alguém do desafio (junto ou por chamada de vídeo) vale +1; não se aplica ao coringa. |
| RN3 | Sequências de 7, 14 e 30 dias seguidos valem +3, +5 e +10 pontos. |
| RN4 | Cada pessoa tem um coringa por mês: vale 0 ponto e não quebra a sequência. |
| RN5 | Só é possível marcar dias entre o início do desafio e hoje; dias marcados podem ser editados e desmarcados. |
| RN6 | O ranking ordena por pontos, depois pela maior sequência atual, depois por nome; há os períodos "Este mês" e "Desde o início". |
| RN7 | Acesso por conta de e-mail e senha, com cadastro, login e recuperação de senha. |
| RN8 | O desafio é criado com um código de 6 caracteres, usado pelas demais pessoas para entrar. |
| RN9 | Só participantes veem os dados do desafio; cada pessoa altera apenas os próprios dias. |
| RN10 | Ao sair do desafio, os dias marcados pela pessoa são apagados e ela deixa o ranking. |

A tela **Regras** do app é a declaração pública dessas regras para as participantes. Ela é tratada como o "contrato" do produto: se o app calcular diferente do que a tela promete, é defeito, mesmo que o cálculo pareça razoável. É o oráculo de *claims* da lista FEW HICCUPPS, de Michael Bolton.

## Onde cada regra é garantida

| Regra | No app | No banco |
|---|---|---|
| Tipos de marcação válidos | Sim | Sim |
| Coringa sem treino com alguém | Sim | Sim |
| Uma marcação por pessoa e dia | Sim | Sim, pelo identificador |
| Cada pessoa altera só os próprios dias | Sim | Sim |
| Um coringa por mês | Sim | **Não** |
| Não marcar dias futuros | Sim | **Não** |

As duas últimas linhas são lacunas conhecidas: quem tiver acesso técnico ao banco poderia contorná-las. Para o contexto de um grupo de amigas, o risco foi aceito, mas fica registrado.

## Perguntas em aberto

Comportamentos que o código implementa de algum jeito, mas que ninguém decidiu de forma explícita. Cada um vira ideia de teste.

1. **Marcação retroativa.** É possível marcar qualquer dia desde o início do desafio. Deveria haver um limite, por exemplo, só os últimos dois dias?
2. **Qual é o "hoje".** O dia vem do relógio do aparelho. Uma pessoa com o relógio adiantado, ou em outro fuso, pode marcar o dia seguinte antes da hora.
3. **Bônus na virada do mês.** O bônus de sequência conta no mês em que o sétimo dia cai, mesmo que a sequência tenha começado no mês anterior.
4. **Empate no ranking.** Pessoas totalmente empatadas recebem posições diferentes (1º e 2º), em ordem alfabética, em vez de dividir a posição.
5. **Voltar ao desafio.** Quem sai e entra de novo recomeça do zero, porque as marcações foram apagadas.

## Para onde ir agora

- Como essas regras viram estratégia: [06 · Plano de testes](06-Plano-de-testes).
