Esta página faz, para o app, o papel que um contrato de API faz para um serviço: descreve o que existe e o formato dos dados.

## Telas

| Grupo | Tela | O que faz |
|---|---|---|
| Acesso | Boas-vindas | Apresenta o app e leva ao login ou ao cadastro |
| Acesso | Login | Entrada com e-mail e senha |
| Acesso | Criar conta | Cadastro com nome, e-mail e senha |
| Acesso | Recuperar senha | Envio do link de redefinição |
| Entrada no desafio | Entre no desafio | Entrada por código de 6 caracteres |
| Entrada no desafio | Novo desafio | Criação com nome e data de início |
| Entrada no desafio | Desafio criado | Exibe o código e compartilha o convite |
| Uso diário | Marcar | Estatísticas do mês, calendário e botão "Marcar hoje" |
| Uso diário | Folha de marcação | Escolha entre treino, dia leve ou coringa, e treino com alguém |
| Uso diário | Ranking | Classificação do mês ou desde o início, com compartilhamento |
| Uso diário | Calendário da participante | Calendário de outra pessoa, somente leitura |
| Uso diário | Regras | Tabela de pontuação e explicação do coringa |
| Uso diário | Perfil | Nome, desafio, código, participantes, tema e saída |
| Estados | Carregando, erro e comemoração | Carregamento, falha ao abrir o desafio e comemoração de sequência |

## Navegação

```
Boas-vindas ─┬─→ Login ──────────┐
             └─→ Criar conta ────┤
                                 ├─→ sem desafio ─→ Entre no desafio ─┬─→ (código) ─────────────┐
                                 │                                   └─→ Novo desafio ─→ Criado ┤
                                 └─→ com desafio ──────────────────────────────────────────────┴─→ Marcar | Ranking | Regras | Perfil
```

## Dados no Firestore

| Coleção | Documento | Campos |
|---|---|---|
| `users` | `{uid}` | `nome`, `email`, `desafioId` |
| `codigos` | `{codigo}` | `desafioId` |
| `desafios` | `{id}` | `nome`, `codigo`, `dataInicio`, `criadoPor` |
| `desafios/{id}/participantes` | `{uid}` | `nome`, `cor` |
| `desafios/{id}/marcacoes` | `{uid}_{aaaa-mm-dd}` | `uid`, `data`, `tipo`, `comAmigo` |

Duas escolhas de modelagem importam para o teste. O identificador da marcação combina pessoa e data, o que impede dois registros para o mesmo dia. E o código de convite é um documento próprio, que as regras não deixam sobrescrever, o que impede alguém de "sequestrar" o código de um desafio existente.

## Regras de segurança

| Recurso | Quem lê | Quem escreve |
|---|---|---|
| Perfil | A própria pessoa | A própria pessoa |
| Código de convite | Qualquer pessoa logada | Criação única, nunca alteração |
| Desafio | Participantes | Quem criou |
| Participante | Participantes | A própria pessoa |
| Marcação | Participantes | A própria pessoa, com tipo, data e identificador válidos |

## Para onde ir agora

- O que o app decide sobre esses dados: [03 · Regras de negócio](03-Regras-de-neg%C3%B3cio).
