Os achados abertos durante a execução. O registro completo de cada um fica na issue; esta página é o índice.

| ID | Título | Prioridade | Severidade | Status | Issue |
|---|---|---|---|---|---|
| DEF-001 | Erro ao abrir o desafio logo após criá-lo no primeiro acesso | Alta | Média | Novo | [#16](https://github.com/pamelatf/move-challenge/issues/16) |

## DEF-001

**Encontrado em:** teste inicial da versão web, no Chrome, logo após criar uma conta nova e seguir o fluxo completo.

**Resultado esperado:** após a criação, a tela principal do desafio é carregada normalmente.

**Resultado atual:** a tela "Não foi possível abrir o desafio" aparece, orientando a sair e entrar de novo. Depois disso, o desafio abre normalmente. O erro não se repetiu nas criações seguintes.

**Hipótese, a confirmar:** o Firestore aplica as gravações primeiro no aparelho e depois as confirma no servidor. Ao criar o desafio, o perfil local passa a apontar para ele antes de o servidor registrar a participação. Se a tela principal ler o desafio nesse intervalo, as regras de segurança negam a leitura, e a tela exibe o erro sem tentar de novo. A hipótese explica a intermitência e a ocorrência no primeiro acesso.

**Como confirmar:** reproduzir com a rede limitada nas ferramentas de desenvolvedor do Chrome, no perfil "Slow 4G".

**Por que prioridade alta com severidade média:** existe contorno e nenhum dado se perde, mas o erro aparece justamente no primeiro contato de cada participante nova com o app.

## Para onde ir agora

- As sugestões que surgiram nos testes: [10 · Backlog de melhorias](10-Backlog-de-melhorias).
