Plano estruturado conforme a **ISO/IEC/IEEE 29119-3**, seção de plano de teste. Os títulos seguem as cláusulas da norma; o conteúdo é o deste projeto.

| | |
|---|---|
| Identificador | PT-MOVE-1.0.0 |
| Item sob teste | Move Challenge 1.0.0, Android (APK) e web |
| Repositório | `pamelatf/move-challenge`, branch `main` |
| Organização | O app em `lib/`, a suíte em `test/` e `firestore-tests/`, a documentação em `docs/testes/` |

## 1. Introdução

### 1.1 Contexto do projeto

O app substitui a contagem manual de um desafio entre amigas, descrito em [Visão do app](01-Vis%C3%A3o-do-app). As participantes não são da área de tecnologia, e o que mais pesa para elas é a confiança no placar. Um ranking errado desmotiva o grupo mais do que qualquer falha visual.

As regras e o design são meus, e o código foi escrito com apoio de IA. Isso cria dois riscos: o viés de quem definiu as regras, que tende a testar o caminho que imaginou, e a falta de familiaridade com cada linha do código. A resposta é derivar os testes das regras declaradas na tela do app, e não da implementação, e usar heurísticas que obrigam a percorrer categorias inteiras.

### 1.2 Base de teste

1. A tela **Regras** do app, que é o que as participantes leem.
2. As regras RN1 a RN10, em [Regras de negócio](03-Regras-de-neg%C3%B3cio), que é o que foi decidido.
3. O design das telas, que define estados, textos e acessibilidade.

Quando 1 e 2 divergirem, o registro aponta a divergência em vez de escolher um lado.

## 2. Contexto do teste

### 2.1 Itens de teste

O APK Android e a versão web, incluindo os fluxos de acesso, entrada no desafio, marcação diária, ranking e perfil, e as regras de segurança do banco.

### 2.2 Escopo

**Dentro do escopo**

- Pontuação, bônus, sequência e coringa, conforme a tela de Regras.
- Ranking, desempate e períodos.
- Cadastro, login, recuperação de senha e entrada por código.
- Sincronização entre aparelhos e comportamento sem internet.
- Interface em tela de celular, tema escuro e acessibilidade básica.
- Privacidade entre participantes e entre desafios.

**Fora do escopo**

- Desempenho sob carga. O grupo tem poucas pessoas.
- Teste de segurança ofensivo.
- iPhone como app nativo. O iPhone é atendido pela versão web.
- Cotas e cobrança do Firebase.

### 2.3 Premissas e restrições

- Uma testadora, com tempo limitado e sem aparelho Android físico.
- Emulador sujeito à virtualização do computador; alternativas são o Chrome em modo celular e o Firebase Test Lab.
- Banco de produção compartilhado com as participantes. A massa de teste usa contas e desafios próprios, identificados como teste.
- Defeitos encontrados são registrados, não corrigidos no mesmo movimento.

## 3. Estratégia de teste

### 3.1 Técnicas e referências

| Referência | Como é usada |
|---|---|
| Heuristic Test Strategy Model, de James Bach | Dimensões do produto (estrutura, função, dados, interfaces, plataforma, operações e tempo), critérios de qualidade e técnicas gerais para escolher o que testar |
| FEW HICCUPPS, de Michael Bolton | Oráculos para decidir se um comportamento é problema, principalmente *claims* e consistência |
| Session-Based Test Management, de Jonathan Bach | Sessões exploratórias com charter, notas, métricas TBS e debriefing |
| Test Heuristics Cheat Sheet, de Elisabeth Hendrickson, James Lyndsay e Dale Emery | Ataques de dados e strings, abordagem contrária, CRUD, siga os dados e interrupções |
| ALTR FACE, de Júlio de Lima | Comportamento de componentes visuais, adaptado ao mobile |
| Teste baseado em risco | Priorização das condições e da ordem de execução |

### 3.2 Priorização

As condições de teste de prioridade **Alta** são as que alteram pontuação, ranking ou o acesso ao desafio. As de prioridade **Média** afetam uso e validação, sem mexer no placar.

### 3.3 Ordem de execução

1. **CT-001** e **S02**, porque cobrem a marcação diária, a ação mais usada.
2. **CT-002** a **CT-005**, que cobrem pontuação e ranking.
3. **S04** e **S05**, sincronização e fidelidade às regras.
4. **CT-006**, **S01** e **S08**, acesso e ciclo de vida dos dados.
5. **S03**, **S06**, **S07** e **S09**, tempo, interface, acessibilidade e cenário completo.

### 3.4 Entregáveis

| Entregável | Onde |
|---|---|
| Condições de teste | `docs/testes/01-Condicoes-de-Teste.docx` |
| Casos de teste | [Casos de teste](07-Casos-de-teste) e `docs/testes/02-Casos-de-Teste.docx` |
| Sessões exploratórias | [Sessões exploratórias](08-Sess%C3%B5es-explorat%C3%B3rias) e `docs/testes/03-Sessoes-Exploratorias.docx` |
| Defeitos | [Defeitos encontrados](09-Defeitos-encontrados) e issues do repositório |
| Dados de teste | `docs/testes/Dados_de_Teste.xlsx` |
| Estimativa de esforço | `docs/testes/Estimativas_de_Esforco.xlsx` |
| Andamento | Project **Move Challenge: Testes** |

### 3.5 Ambiente de teste

| | Principal | Alternativo |
|---|---|---|
| Plataforma | Emulador Android (Pixel 8, Android 15) | Chrome em modo celular |
| Build | APK de release | `flutter run -d chrome` |
| Banco | Firestore `move-challenge-b5aa8` | O mesmo |
| Segundo aparelho | Chrome com outra conta | Firebase Test Lab |

### 3.6 Dados de teste

Contas e desafios exclusivos para teste, descritos na planilha de dados. Como o app permite marcar dias passados, sequências longas são montadas em minutos, sem esperar dias reais. Casos que dependem do relógio usam a alteração de data e hora do emulador.

### 3.7 Critérios de entrada

- APK de release gerado a partir da `main`, com o CI verde.
- Regras de segurança publicadas no Firebase.
- Contas de teste criadas.

### 3.8 Critérios de saída

- Os 6 casos de teste executados, com resultado registrado.
- As sessões de prioridade alta (S02, S04 e S05) executadas e com debriefing.
- Nenhum defeito de severidade alta em aberto sem decisão registrada.
- Relatório de conclusão com a história de teste: o que foi coberto, o que ficou de fora e quais riscos permanecem.

### 3.9 Critérios de suspensão e retomada

**Suspender** quando o app não abrir, o login falhar para todas as contas ou o banco estiver inacessível. **Retomar** após restabelecido o ambiente, reexecutando a sessão ou o caso interrompido desde o início.

### 3.10 Métricas

| Métrica | Valor hoje |
|---|---|
| Casos de teste executados | 0 de 6 |
| Sessões executadas | 0 de 9 |
| Defeitos abertos | 1 |
| Melhorias registradas | 1 |
| Testes automatizados | 46 Flutter e 17 de regras |
| Esforço estimado (três pontos) | cerca de 13 horas |

## 4. Riscos

### 4.1 Riscos de produto

| Risco | Impacto | Tratamento |
|---|---|---|
| Pontuação ou bônus calculados diferente do que a tela de Regras promete | Alto | Testes de unidade, CT-001 a CT-003 e sessão S05 |
| Dia considerado "hoje" pelo relógio do aparelho | Alto | Sessão S03, com relógio e fuso alterados |
| Marcação feita sem internet perdida ou duplicada | Alto | CT-13 e sessão S04 |
| Participante vendo ou alterando dados de outro desafio | Alto | Testes das regras no emulador e sessão S08 |
| Falha no primeiro acesso após criar o desafio | Alto | [#16](https://github.com/pamelatf/move-challenge/issues/16) |
| Marcação retroativa usada para inflar a pontuação | Médio | Pergunta em aberto em [Regras de negócio](03-Regras-de-neg%C3%B3cio) |
| Instalação do APK bloqueada pelo Play Protect | Médio | Orientação na mensagem de convite |
| Uso difícil para quem tem baixa visão | Médio | Sessão S07 |

### 4.2 Riscos de projeto

| Risco | Impacto | Tratamento |
|---|---|---|
| Viés de quem definiu as regras | Alto | Casos derivados da tela de Regras e heurísticas de varredura |
| Ausência de aparelho Android físico | Médio | Emulador, Chrome e testadora beta |
| Computador sem virtualização para o emulador | Médio | Firebase Test Lab como alternativa |
| Uma única pessoa testando | Médio | Debriefing registrado por escrito ao fim de cada sessão |

## 5. Papéis e responsabilidades

| Papel | Responsabilidade |
|---|---|
| Analista de testes | Planeja, executa, registra achados e mantém esta wiki |
| Desenvolvedora | Corrige os achados registrados, em ciclo próprio |
| Testadora beta | Uma participante do grupo, que usa a versão antes das demais |

## 6. Marcos

| Marco | Situação |
|---|---|
| App 1.0.0 compilado e rodando no emulador | Concluído |
| Suíte automatizada e CI com geração de APK | Concluído |
| Documentação de teste e Project de acompanhamento | Concluído |
| Execução dos casos e sessões de prioridade alta | A iniciar |
| Distribuição para a testadora beta | Planejado |
| Versão web para iPhone publicada | Pendente |
| Distribuição para o grupo | Planejado |

## Para onde ir agora

- A especificação de cada caso: [07 · Casos de teste](07-Casos-de-teste).
- Os charters das sessões: [08 · Sessões exploratórias](08-Sess%C3%B5es-explorat%C3%B3rias).
