Casos roteirizados no formato da ISO/IEC/IEEE 29119-3. São o que precisa ser repetido igual a cada nova versão: a regressão do placar. Os resultados de cada execução ficam registrados na issue correspondente.

Um detalhe que torna estes casos rápidos de preparar: como o app permite marcar dias passados, uma sequência de 7 dias é montada em poucos minutos.

## CT-001 · Validar que o dia de treino marcado hoje soma 1 ponto no mês

| | |
|---|---|
| Prioridade | Alta |
| Rastreabilidade | CT-01 (RN1) |
| Issue | [#1](https://github.com/pamelatf/move-challenge/issues/1) |

**Pré-condições**

- Usuária logada e participante de um desafio já iniciado
- Dia de hoje ainda sem marcação
- Valor atual de "pontos no mês" anotado

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Abrir o aplicativo | Aba Marcar é exibida com as estatísticas e o calendário do mês |
| 2 | Tocar em "Marcar hoje" | Folha de marcação abre com a data de hoje por extenso |
| 3 | Selecionar "Treinei" | Opção fica destacada e o botão Salvar é habilitado |
| 4 | Tocar em "Salvar" | Aviso "Dia salvo"; o dia de hoje exibe o ícone de treino e "pontos no mês" aumenta em 1 |

**Pós-condições**

- O ranking mostra +1 ponto para a usuária em "Este mês" e em "Desde o início"
- Outra participante vê a atualização no próprio aparelho

## CT-002 · Validar que o bônus de +3 é concedido e a comemoração exibida ao completar 7 dias seguidos

| | |
|---|---|
| Prioridade | Alta |
| Rastreabilidade | CT-03 (RN3) |
| Issue | [#2](https://github.com/pamelatf/move-challenge/issues/2) |

**Pré-condições**

- Desafio com data de início no dia 1 do mês atual ou antes
- Os 6 dias anteriores a hoje marcados como treino, todos no mês atual
- Dia de hoje sem marcação; estatística mostra 6 dias seguidos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Abrir a aba Marcar | Estatística de sequência exibe 6 dias seguidos |
| 2 | Tocar em "Marcar hoje", selecionar "Treinei" e tocar em "Salvar" | Tela de comemoração exibe "7 dias seguidos", "+3 pontos de bônus" e a próxima meta de 14 dias |
| 3 | Tocar em "Continuar" | Retorno à aba Marcar com 7 dias seguidos e "pontos no mês" aumentado em 4 |

**Pós-condições**

- No ranking, os detalhes da usuária exibem "+3 de bônus"

## CT-003 · Validar que o segundo coringa no mesmo mês fica indisponível

| | |
|---|---|
| Prioridade | Alta |
| Rastreabilidade | CT-05 (RN4) |
| Issue | [#3](https://github.com/pamelatf/move-challenge/issues/3) |

**Pré-condições**

- Coringa já usado em um dia do mês atual
- Outro dia passado do mesmo mês sem marcação

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Observar a estatística de coringas | Exibe 0 coringas restantes |
| 2 | Tocar no dia passado sem marcação | Folha de marcação abre |
| 3 | Observar a opção "Usar coringa" | Opção desabilitada com o texto "Coringa do mês já usado" |
| 4 | Tocar na opção "Usar coringa" | Nada é selecionado e o botão Salvar continua desabilitado |

**Pós-condições**

- Nenhuma marcação é criada para o dia

## CT-004 · Validar que desmarcar um dia remove sua pontuação e quebra a sequência

| | |
|---|---|
| Prioridade | Alta |
| Rastreabilidade | CT-07 (RN5) |
| Issue | [#4](https://github.com/pamelatf/move-challenge/issues/4) |

**Pré-condições**

- Anteontem, ontem e hoje marcados como treino, no mês atual
- Estatística mostra 3 dias seguidos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Tocar no dia de ontem no calendário | Folha abre com "Treinei" selecionado e o botão "Desmarcar dia" visível |
| 2 | Tocar em "Desmarcar dia" | Aviso "Dia desmarcado"; o dia de ontem fica sem marcação |
| 3 | Observar as estatísticas | "Pontos no mês" diminui em 1 e a sequência passa a 1 dia |

**Pós-condições**

- O ranking reflete a nova pontuação para todas as participantes

## CT-005 · Validar o desempate do ranking pela maior sequência atual

| | |
|---|---|
| Prioridade | Alta |
| Rastreabilidade | CT-08 (RN6) |
| Issue | [#5](https://github.com/pamelatf/move-challenge/issues/5) |

**Pré-condições**

- Participantes A e B com a mesma pontuação no mês
- A com dias marcados ontem e hoje (sequência 2)
- B com dias marcados no início do mês e sequência atual 0

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Abrir a aba Ranking com o período "Este mês" | A aparece acima de B, ambas com a mesma pontuação |
| 2 | Trocar para "Desde o início" | A ordem é recalculada pela pontuação total, mantendo o mesmo critério de desempate |

**Pós-condições**

- N/A

## CT-006 · Validar a entrada em um desafio com o código digitado em minúsculas

| | |
|---|---|
| Prioridade | Alta |
| Rastreabilidade | CT-11 (RN8) |
| Issue | [#6](https://github.com/pamelatf/move-challenge/issues/6) |

**Pré-condições**

- Desafio existente com código conhecido
- Segunda conta criada e ainda sem desafio

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Entrar no app com a segunda conta | Tela "Entre no desafio" é exibida |
| 2 | Digitar o código em letras minúsculas | O campo exibe o código em letras maiúsculas |
| 3 | Tocar em "Entrar no desafio" | Aba Marcar é exibida com o nome do desafio no topo |
| 4 | Abrir a aba Perfil | A nova participante aparece na lista do grupo |

**Pós-condições**

- A nova participante aparece no ranking, com 0 pontos, para as demais participantes

## Para onde ir agora

- O que não cabe em roteiro: [08 · Sessões exploratórias](08-Sess%C3%B5es-explorat%C3%B3rias).
