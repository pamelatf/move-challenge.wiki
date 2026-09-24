O Move Challenge registra um desafio de atividade física entre amigas. Cada pessoa marca os dias em que se movimentou, acumula pontos e sequências e acompanha o ranking do grupo em tempo real.

## Para quem

Um grupo pequeno, de até umas dez pessoas, com celulares Android e iPhone, morando em cidades diferentes. Isso explica duas decisões: a distribuição por APK e versão web, sem loja de aplicativos, e a regra que aceita treino com alguém do desafio também por chamada de vídeo.

## Do que ele é feito

| Camada | Tecnologia |
|---|---|
| Aplicativo | Flutter e Dart, com Material 3 |
| Autenticação | Firebase Authentication, por e-mail e senha |
| Banco de dados | Cloud Firestore, com sincronização em tempo real e funcionamento offline |
| Segurança dos dados | Regras do Firestore em `firestore.rules` |
| Injeção de dependências | Provider |
| Integração contínua | GitHub Actions |

As telas dependem apenas das interfaces em `lib/data/repositories.dart`. Por isso os testes de tela usam implementações falsas e não precisam do Firebase, e as regras de pontuação ficam isoladas em `lib/domain/`, sem dependência de interface nem de banco.

## Como é distribuído

| Plataforma | Forma |
|---|---|
| Android | APK instalado diretamente, gerado localmente ou pelo job de CI |
| iPhone | Versão web, adicionada à tela de início pelo Safari |

## Como gerar uma cópia

O passo a passo completo, para Windows, está no [README](https://github.com/pamelatf/move-challenge#readme). Em resumo: instalar o Flutter e o Android Studio, criar um projeto no Firebase com Authentication e Firestore, gerar as pastas de plataforma com `flutter create .`, configurar o Firebase no app e rodar `flutter build apk --release`.

## Para onde ir agora

- As telas e o modelo de dados: [02 · Telas e dados](02-Telas-e-dados).
- As regras que o app aplica: [03 · Regras de negócio](03-Regras-de-neg%C3%B3cio).
