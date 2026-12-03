# ⚽ Kickoff — Football Manager Mobile

> O jogo de gestão de futebol mobile-first que supera o Football Manager.

![Flutter](https://img.shields.io/badge/Flutter-3.24-027dfd?style=flat-square&logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.5-00b4ab?style=flat-square&logo=dart)
![Flame](https://img.shields.io/badge/Flame-1.18-e65100?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-10.x-ffca28?style=flat-square&logo=firebase&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-00c853?style=flat-square)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-orange?style=flat-square)

---

##  Sobre o Projeto

**Kickoff** é um jogo de gestão de futebol para iOS e Android construído com Flutter e Dart. O jogador assume o papel de treinador e diretor desportivo de um clube real, com controlo total sobre plantel, táticas, transferências, finanças e progressão de carreira ao longo de várias épocas.

Ao contrário do Football Manager Mobile, o Kickoff foi desenhado **exclusivamente para ecrãs tácteis**: interface otimizada para o polegar, sessões de 5–15 minutos, e uma narrativa viva onde cada jogador tem personalidade, emoções e vida própria geradas por IA.

>  **Estado atual:** Em desenvolvimento ativo. Sprint 1 em curso — fundações e motor de simulação.

---

##  Funcionalidades

### Core do Jogo
-  **Motor de Simulação Tick-Based** — 90 ticks por jogo com eventos narrativos únicos e probabilidades dinâmicas
-  **Personalidade dos Jogadores** — 20 traços de personalidade, estado emocional dinâmico (felicidade, motivação, confiança, forma)
-  **Editor de Táticas** — Drag & drop no campo, 10 formações, sliders de estilo de jogo, instruções individuais por jogador
-  **Visualização Flame** — Campo 2D em tempo real com pontos animados, heatmaps e comentário ao vivo
-  **Carreira do Treinador** — Árvore de habilidades em 5 ramos: Tática, Motivação, Scout, Negociação, Desenvolvimento

### Gestão e Economia
-  **Transferências com Negociação** — Diálogo dinâmico com agentes, cláusulas especiais, scout por regiões do mundo
-  **Sistema Financeiro Completo** — Bilheteira, direitos TV, patrocinadores, FFP, orçamentos por época
-  **Ligas Reais** — Dados via API-Football: 60+ ligas, jogadores reais, competições europeias
-  **Presidentes com Personalidade** — Paciência, ambição e estilo de jogo preferido afetam a tua continuidade no clube

### Multijogador
-  **Ligas Privadas** — Até 20 amigos, calendário automático, chat integrado, rankings
-  **Mercado Partilhado** — Transferências reais entre gestores humanos, leilões públicos
-  **Desafios Semanais** — Missões globais com rankings e recompensas exclusivas

---

## 🛠️ Stack Técnica

### Frontend — Flutter / Dart

| Package | Versão | Uso |
|---|---|---|
| `flutter_riverpod` | ^2.5.0 | State management global |
| `go_router` | ^14.0.0 | Navegação declarativa |
| `flame` | ^1.18.0 | Visualização do jogo 2D |
| `isar` | ^3.1.0 | Base de dados local offline |
| `freezed` | ^2.4.0 | Data classes imutáveis |
| `dio` | ^5.4.0 | HTTP client para APIs |
| `fl_chart` | ^0.68.0 | Gráficos financeiros e stats |
| `purchases_flutter` | ^6.7.0 | RevenueCat — monetização |

### Backend — Dart Frog

| Package | Versão | Uso |
|---|---|---|
| `dart_frog` | ^1.4.0 | Framework backend em Dart |
| `postgres` | ^3.3.0 | PostgreSQL driver |
| `redis_dart` | ^4.0.0 | Cache e sessões |
| `dart_jsonwebtoken` | ^2.12.0 | Autenticação JWT |

### Infraestrutura

| Serviço | Uso |
|---|---|
| PostgreSQL 16 | Base de dados principal |
| Redis 7.2 | Cache, sessões e rankings |
| Firebase Auth + FCM | Autenticação e notificações push |
| Google Cloud Run | Backend Dart Frog containerizado |
| API-Football v3 | Dados reais de jogadores e ligas |
| RevenueCat | Gestão de subscriptions e IAP |

---

##  Arquitetura

O projeto usa **Clean Architecture** estrita com três camadas: Data, Domain e Presentation.

```
# Regras de dependência: presentation → domain ← data

lib/
├── core/
│   ├── di/              # GetIt + Injectable
│   ├── router/          # GoRouter
│   ├── theme/           # Design system
│   └── network/         # Dio + interceptors
│
├── features/
│   ├── auth/
│   ├── dashboard/
│   ├── squad/           # data / domain / presentation
│   ├── tactics/
│   ├── match/
│   ├── transfers/
│   ├── finances/
│   ├── career/
│   └── multiplayer/
│
├── simulation/          # Motor em Dart puro
│   ├── engine/
│   ├── ai/
│   └── events/
│
└── flame_game/          # Visualização 2D
    ├── components/
    └── overlays/
```

Cada feature segue a mesma estrutura interna:

```
features/squad/
├── data/
│   ├── datasources/     # Isar DB + API-Football
│   ├── models/          # @freezed @JsonSerializable
│   └── repositories/    # Implementações
├── domain/
│   ├── entities/        # Dart puro, zero dependências
│   ├── repositories/    # Interfaces abstratas
│   └── usecases/        # Uma responsabilidade cada
└── presentation/
    ├── providers/        # AsyncNotifier (Riverpod)
    ├── screens/
    └── widgets/
```

---

##  Motor de Simulação

O coração do Kickoff é um motor de simulação em **Dart puro** — sem dependências externas, completamente testável. Cada jogo corre em **90 ticks** (1 por minuto), onde probabilidades dinâmicas calculam eventos baseados em atributos, tática e estado emocional dos jogadores.

```dart
// Motor tick-based — simula 90 minutos
Stream<SimulationState> simulateMatch(Match match) async* {
  var state = SimulationState.initial(match);

  for (int tick = 1; tick <= 90; tick++) {
    state = await _processTick(state, tick);
    yield state;
  }
}

// Distribuição de eventos por tick (15% chance por minuto)
// 20% → remate | 8% → golo  | 15% → falta
//  5% → cartão | 3% → lesão | 12% → canto
```

**Fatores que influenciam cada evento:**
-  **Atributos** — Rating posicional ponderado por posição
-  **Estado** — Fitness, motivação e confiança multiplicam o poder
-  **Tática** — Compatibilidade formação vs adversário
-  **Casa/Fora** — Bónus de +5% para a equipa da casa

---

## 🗓️ Roadmap

| Sprint | Semanas | Foco |
|---|---|---|
| **S1** | 1–2 | Setup Flutter, Clean Architecture, Isar DB, GoRouter, Design System, Firebase Auth, modelos Freezed |
| **S2** | 3–4 | MatchEngine, ProbabilityCalculator, EventGenerator, NarrativeGenerator, PlayerBehaviorAI, testes unitários |
| **S3** | 5–6 | Dashboard, gestão de plantel, editor de táticas, integração API-Football, sistema de competições |
| **S4** | 7–8 | Campo 2D Flame, pontos animados, substituições em tempo real, discurso ao intervalo |
| **S5** | 9–10 | Motor de negociação, scout network, sistema financeiro, Fair Play Financeiro |
| **S6** | 11–12 | Árvore de habilidades, presidentes, backend Dart Frog, ligas privadas, rankings globais |
| **S7** | 13–14 | RevenueCat, notificações push, localização (5 idiomas), beta testing, App Store e Google Play |

---

## 💻 Setup Local

### Pré-requisitos

```bash
# Flutter SDK (stable channel)
flutter --version  # deve ser 3.24.x ou superior

# Dart SDK (incluído no Flutter)
dart --version     # deve ser 3.5.x ou superior

# Firebase CLI
npm install -g firebase-tools
```

### Instalação

```bash
# Clonar o repositório
git clone https://github.com/EuGhoooost/kickoff.git
cd kickoff

# Instalar dependências
flutter pub get

# Gerar código (Freezed + Riverpod + Isar)
dart run build_runner build --delete-conflicting-outputs

# Configurar Firebase
flutterfire configure

# Correr em modo debug
flutter run
```

### Variáveis de Ambiente

Cria um ficheiro `.env` baseado no `.env.example`:

```env
API_FOOTBALL_KEY=a_tua_chave_api
REVENUE_CAT_IOS=appl_xxxxxxxx
REVENUE_CAT_ANDROID=goog_xxxxxxxx
BACKEND_URL=https://api.kickoff.app
```

---

##  Monetização

O Kickoff usa um modelo **freemium ético** — sem pay-to-win, sem vantagem competitiva por dinheiro real.

| Tier | Preço | Inclui |
|---|---|---|
| **Gratuito** | €0 | Primeira Liga Portugal, carreira básica, simulação completa |
| **Pro** | €2.99/mês | 60+ ligas, Europa, multijogador completo, scout avançado, sem anúncios |
| **Anual** | €19.99/ano | Tudo do Pro com desconto |
| **Cosmética** | €0.99–€1.99 | Estádios, kits retro, badges, temas visuais |

>  **Regra de ouro:** Nenhuma compra afeta atributos de jogadores, velocidade do jogo ou vantagem competitiva de qualquer tipo.

---

##  Contribuir

1. Faz fork do repositório
2. Cria uma branch para a tua feature (`git checkout -b feature/nome-da-feature`)
3. Faz commit das tuas alterações (`git commit -m 'feat: adiciona X'`)
4. Push para a branch (`git push origin feature/nome-da-feature`)
5. Abre um Pull Request

---

##  Licença

Este projeto está licenciado sob a licença MIT — vê o ficheiro [LICENSE](LICENSE) para detalhes.

---

<p align="center">
  Feito com ❤️ e Flutter por <a href="https://github.com/EuGhoooost">GhostDev</a>
</p>
