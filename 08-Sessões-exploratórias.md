Sessões de teste exploratório no formato do Session-Based Test Management, descrito por Jonathan Bach em 2000. Cada sessão é um bloco de tempo sem interrupções, com uma missão (o charter) e um relatório que outra pessoa consegue revisar.

## Como cada sessão funciona

- **Duração:** 45 minutos.
- **Charter:** três linhas, no formato "Explore, Com, Para descobrir". A heurística escolhida entra no campo "Com".
- **Notas:** marcadas como (I) informação ou (R) risco.
- **Defeitos e perguntas:** registrados separadamente. Defeitos são problemas do produto; perguntas são dúvidas sobre o que deveria acontecer.
- **Métricas TBS:** proporção aproximada do tempo em teste, investigação de defeitos e preparação, e quanto seguiu o charter versus oportunidade.
- **Debriefing:** ao final, um resumo escrito no roteiro PROOF (passado, resultados, obstáculos, próximos passos e percepção), registrado como comentário na issue.

## Fila de sessões

| ID | Módulo | Heurística | Condições | Issue |
|---|---|---|---|---|
| S01 | Cadastro e login | Ataques de strings e de tipos de dados (Test Heuristics Cheat Sheet) | CT-10 | [#7](https://github.com/pamelatf/move-challenge/issues/7) |
| S02 | Marcação diária | Sabedoria em Testes, com foco em adotar a abordagem contrária | CT-02, CT-05, CT-06 | [#8](https://github.com/pamelatf/move-challenge/issues/8) |
| S03 | Sequências e bônus | a dimensão Tempo do HTSM (virada de dia e de mês, relógio do aparelho alterado) | CT-03, CT-04 | [#9](https://github.com/pamelatf/move-challenge/issues/9) |
| S04 | Sincronização | Flow Testing do HTSM e a heurística de Interrupções (modo avião, app fechado no meio da ação) | CT-09, CT-13 | [#10](https://github.com/pamelatf/move-challenge/issues/10) |
| S05 | Ranking e Regras | Claims Testing do HTSM e os oráculos FEW HICCUPPS | CT-01, CT-08 | [#11](https://github.com/pamelatf/move-challenge/issues/11) |
| S06 | Interface | a heurística ALTR FACE, adaptada a componentes mobile | Todas | [#12](https://github.com/pamelatf/move-challenge/issues/12) |
| S07 | Acessibilidade | o critério Usability do HTSM (TalkBack, fonte ampliada e tema escuro) | CT-01, CT-08 | [#13](https://github.com/pamelatf/move-challenge/issues/13) |
| S08 | Ciclo de vida dos dados | CRUD e Siga os Dados (Test Heuristics Cheat Sheet) | CT-12 | [#14](https://github.com/pamelatf/move-challenge/issues/14) |
| S09 | Cenário completo | Scenario Testing e User Testing do HTSM | Todas | [#15](https://github.com/pamelatf/move-challenge/issues/15) |

## Charters

### S01 · Cadastro e login

> **Explore** o cadastro e o login  
> **Com** Ataques de strings e de tipos de dados (Test Heuristics Cheat Sheet)  
> **Para descobrir** se as validações aceitam ou rejeitam entradas de forma coerente e com mensagens claras

### S02 · Marcação diária

> **Explore** a marcação diária  
> **Com** Sabedoria em Testes, com foco em adotar a abordagem contrária  
> **Para descobrir** se o app impede ações contrárias às regras, como dois coringas, coringa com treino em dupla e dias futuros

### S03 · Sequências e bônus

> **Explore** as sequências e os bônus  
> **Com** a dimensão Tempo do HTSM (virada de dia e de mês, relógio do aparelho alterado)  
> **Para descobrir** se o cálculo de sequência depende do relógio de forma frágil

### S04 · Sincronização

> **Explore** o uso simultâneo em dois aparelhos  
> **Com** Flow Testing do HTSM e a heurística de Interrupções (modo avião, app fechado no meio da ação)  
> **Para descobrir** se marcações concorrentes ou interrompidas geram dados inconsistentes

### S05 · Ranking e Regras

> **Explore** o ranking e a tela de Regras  
> **Com** Claims Testing do HTSM e os oráculos FEW HICCUPPS  
> **Para descobrir** se o que o app promete na tela de Regras corresponde ao que ele calcula

### S06 · Interface

> **Explore** as telas Marcar, Ranking e Perfil  
> **Com** a heurística ALTR FACE, adaptada a componentes mobile  
> **Para descobrir** se folha de marcação, botão flutuante e avisos se sobrepõem, somem na hora errada ou ficam inalcançáveis

### S07 · Acessibilidade

> **Explore** a marcação do dia e o ranking  
> **Com** o critério Usability do HTSM (TalkBack, fonte ampliada e tema escuro)  
> **Para descobrir** se uma pessoa com baixa visão consegue marcar o dia e entender sua posição

### S08 · Ciclo de vida dos dados

> **Explore** a edição de nome e a saída do desafio  
> **Com** CRUD e Siga os Dados (Test Heuristics Cheat Sheet)  
> **Para descobrir** se as alterações se propagam para o ranking, o calendário e os aparelhos das outras participantes

### S09 · Cenário completo

> **Explore** uma semana típica de uma participante  
> **Com** Scenario Testing e User Testing do HTSM  
> **Para descobrir** se a experiência completa faz sentido para quem não é da área de tecnologia

## Sobre a ALTR FACE no mobile

A ALTR FACE foi criada para aplicações web modernas, mas se aplica bem aqui, porque o Flutter desenha os próprios componentes. Exemplos na sessão S06: **Layers**, o aviso "Dia salvo" aparece por cima do botão "Marcar hoje"; **Achievable**, o calendário inteiro fica acessível em uma tela pequena; **Expansion**, um nome de 30 caracteres quebra a linha do ranking.

## Para onde ir agora

- O que a execução encontrou: [09 · Defeitos encontrados](09-Defeitos-encontrados).
