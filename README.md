# Encontre um Parceiro

App mobile (iOS + Android) que conecta membros de uma mesma instituição
(associações, clubes de serviço…) pelos negócios que possuem, para que
prefiram negociar entre si. Caso de uso central: um membro viajando precisa de
um serviço e dá preferência a um colega de associação que esteja por perto.

**Fase atual:** MVP de demonstração, **sem backend real** — todos os dados vêm
de uma camada mockada in-memory atrás de uma interface de repositório.

## Stack

- **React Native + Expo (SDK 54) + TypeScript** (React 19, RN 0.81)
- **react-navigation** (stack + bottom tabs com barra customizada)
- **react-native-maps** (aba Mapa; com fallback estilizado)
- Fontes: **Libre Franklin** (Direção A) e **Hanken Grotesk** (Direção B)

## Rodando

```bash
npm install --legacy-peer-deps   # necessário (React 19 × peers do react-navigation)
npm start                        # abre o Expo Dev Tools
npm run android                  # ou: npm run ios
npm run typecheck                # tsc --noEmit
```

> O `--legacy-peer-deps` é obrigatório no install — sem ele o npm aborta por
> conflito de peer dependencies. Ver detalhes em [CLAUDE.md](CLAUDE.md).

### Testar no iPhone/Android via Expo Go (tunnel)

Forma usada para apresentar a demo sem build nativo:

```bash
npm start -- --tunnel    # ou: npx expo start --tunnel
```

1. Instale o **Expo Go** (App Store / Play Store).
2. **iOS:** aponte a **câmera do sistema** para o QR do terminal → abre no Expo Go.
   **Android:** escaneie o QR pelo próprio Expo Go.
3. A primeira carga empacota o JS (~30-60s).

> **Versão do SDK importa:** o Expo Go do iOS só roda o **SDK mais recente**. Se a
> App Store atualizar o Expo Go para um SDK acima do projeto, dá erro de
> incompatibilidade — aí é preciso subir o `expo` para o mesmo SDK (foi o que
> fizemos do 52 → 54). O `--tunnel` baixa o `@expo/ngrok` na 1ª vez e às vezes
> precisa de uma 2ª tentativa (instabilidade do ngrok).

## Testes e2e (Playwright sobre o build web)

Não há emulador no fluxo de CI desta fase, então os e2e rodam contra o build
**web** (React Native Web) — o mesmo código React, renderizado no navegador.
Cobrem o fluxo do membro (busca, filtro por categoria, silo por organização,
membro suspenso fora da busca, detalhe com selo), troca de tema A/B, privacidade
e admin (gerar convite, aprovar pendente).

```bash
npm run build:web   # gera dist-web/ (necessário antes do e2e)
npm run test:e2e    # Playwright (Chromium, viewport de celular)
npm run test:e2e:ui # modo interativo
```

O `e2e/smoke.spec.ts` também salva um screenshot de cada tela em
`e2e/screenshots/`. O mapa real (`react-native-maps`) não roda na web; os testes
verificam o **fallback** estilizado.

> **Mapa:** no Expo Go (SDK 54) o `react-native-maps` costuma renderizar um mapa
> real — no iOS via Apple Maps, sem precisar de API key. Onde o módulo nativo não
> existe (web, ou ambientes sem o módulo), a aba Mapa cai num **fallback
> estilizado** (pins + card) que não quebra a demo. Para um app de produção (e
> Google Maps no Android, que exige API key em `app.json`), gere um
> *development build*:
> ```bash
> npx expo prebuild
> npx expo run:android   # ou run:ios
> ```

## Arquitetura — a regra que sustenta tudo

**Nenhuma tela acessa dados diretamente.** Todo acesso passa pela interface
[`DataRepository`](src/data/DataRepository.ts). Hoje a implementação ativa é
[`MockDataRepository`](src/data/mock/MockDataRepository.ts) (JSON in-memory).
Para migrar para o Supabase, basta criar `SupabaseDataRepository` implementando
o mesmo contrato e trocá-lo em
[`RepositoryContext`](src/data/RepositoryContext.tsx) — **nenhuma tela muda**.

```
Tela → useRepository() → DataRepository (interface) → MockDataRepository (hoje)
                                                     → SupabaseDataRepository (futuro)
```

### Estrutura de pastas

```
src/
├─ theme/           Tokens das duas direções (A/B), ThemeProvider, fontes
├─ navigation/      Root stack, tab navigator, barra de abas customizada
├─ data/            ← CAMADA DE DADOS
│  ├─ types.ts              Entidades de domínio
│  ├─ DataRepository.ts     Interface (contrato único)
│  ├─ RepositoryContext.tsx Provider + useRepository()
│  └─ mock/                 MockDataRepository + seed (Maringá-PR)
├─ features/        Telas por feature (onboarding, search, map, business,
│                   profile, admin)
├─ components/      UI reutilizável (AppText, Button, Card, VerifiedBadge,
│                   Toggle, TextField, Chip, SegmentedControl, States…)
└─ utils/           distance (haversine), businessHours, contact, useAsync
```

## Telas implementadas

| Fluxo | Tela |
|-------|------|
| Onboarding | Entrada · Aceitar convite (código, LGPD, sem CPF) |
| **Membro** | **Buscar** · **Detalhe do negócio** (selo verificado, WhatsApp/Ligar) |
| Membro | Mapa · Meu negócio · Perfil & Privacidade |
| Admin | Gestão de membros (gerar convite, aprovar/suspender) |

## Duas direções visuais (tema trocável)

O design aprovado traz duas direções. Ambas estão implementadas como temas
trocáveis; **B (Caloroso Moderno)** é o padrão. Para alternar em runtime: aba
**Perfil → Conta → Aparência**.

- **A — Institucional Clássico:** Libre Franklin, cantos firmes, azul sólido,
  barra de abas fixa.
- **B — Caloroso Moderno:** Hanken Grotesk, cantos arredondados, creme quente,
  navegação flutuante.

## Dados mockados

Conteúdo realista de **Maringá/PR** (e Londrina): clubes da Rede de Parceiros
(nome fictício e neutro para a demo), ~13 negócios com coordenadas reais
distribuídos pelas categorias, membros com status variados. Um clube/negócio
**Rotary** existe para provar o *silo* por organização (um membro da Rede de
Parceiros não o vê). Membros **suspensos** somem da busca.

Usuário logado na demo: **Paulo Andrade** (Clube Parceiros Maringá Centro,
também admin do clube), dono da "Auto Mecânica do Paulo".

## Fora do escopo desta fase

Avaliações, chat, push, favoritos, painéis de organização/plataforma, upload
real de fotos, autenticação real.
