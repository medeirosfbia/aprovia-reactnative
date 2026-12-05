# AprovIA — App (Expo / React Native)

Aplicativo do AprovIA, plataforma de estudos com tutores de IA de **Matemática** e **Inglês**, simulados e
materiais de estudo. O mesmo código gera o app Android e a versão web publicada na Vercel.

**Produção (web):** https://aprovia.vercel.app/login

## Onde o app se encaixa

```text
 App (este repositório)  ──login/cadastro/foto──▶  API Java (manager_back)  ── PostgreSQL, Blob (fotos)
   Android / Web (Vercel)                           EXPO_PUBLIC_AUTH_API
          │
          └──chat, provas, materiais, dashboard──▶  API Python (python_ProjetoIA_BackEnd)
                                                    EXPO_PUBLIC_API_URL
                                                    ── Ollama, MongoDB, Blob (materiais), filas
                                                          │
                                                          ▼
                                     Azure Functions (aprovia_consumers_messaging)
                                     ── histórico do chat e notificações push (Expo)
```

O login na API Java devolve um JWT (`Bearer ...`) com o usuário no claim `sub` e o papel em `role`. O app envia
esse mesmo token para a API Python, que valida com a chave compartilhada. A infraestrutura está em
`aprovia-infra-terraform`.

| Serviço | URL de produção |
| --- | --- |
| Front-end web | https://aprovia.vercel.app |
| API Java (`EXPO_PUBLIC_AUTH_API`) | https://ca-aprovia-java.whitedesert-5854faf6.eastus.azurecontainerapps.io |
| API Python (`EXPO_PUBLIC_API_URL`) | https://aprovia-api-p6ggb.eastus.cloudapp.azure.com |

## Funcionalidades

- **Conta:** login, cadastro, "manter conectado", logout, edição e exclusão do perfil, foto de perfil
  (escolhida na galeria, enviada à API Java).
- **Chat com tutores:** `qwen2-math` (Matemática) e `llama3` (Inglês). Resposta em streaming quando o ambiente
  suporta, com Markdown seguro (sem HTML arbitrário), leitura em voz alta (TTS) e ditado por voz.
- **Histórico:** lista das últimas conversas (a API devolve até 10), abertura por deep link (`/chat/[chatId]`) e
  exclusão.
- **Provas (simulados):** lista das provas publicadas, resolução, resultado com correção e histórico de tentativas.
- **Materiais:** pastas por matéria (ex.: `matematica`, `ingles`), detalhes e download dos arquivos.
- **Meu progresso (dashboard):** desempenho atual, meta, tentativas, constância, evolução, tópicos fracos e
  recomendações (provas para fazer ou refazer, questões para revisar, pasta de materiais).
- **Gerenciamento (só admin):** envio, substituição e exclusão de PDFs nos materiais; criação, edição e exclusão de
  provas e consulta das respostas de todos os usuários. A tela redireciona quem não tem `role` `ADMIN` no token.
- **Notificações push (só Android):** o app registra o `ExpoPushToken` na API Python após o login e o remove no
  logout. Ao tocar na notificação, abre a prova (`exam_published`), a pasta do material (`material_created`) ou o
  chat (`daily_reminder`). Na web as notificações push não estão disponíveis.
- Ajuda/FAQ, tema claro/escuro e layout responsivo (sidebar no desktop, menu no celular).

## Stack

- Expo SDK 57, React Native 0.86, React 19, TypeScript, Expo Router (rotas em `src/app`)
- axios (APIs), `fetch` com leitura do corpo em streaming (chat)
- expo-secure-store (token no Android) / AsyncStorage (web)
- expo-notifications, expo-speech, expo-speech-recognition, expo-image-picker, expo-document-picker,
  expo-file-system, expo-sharing
- react-native-marked (Markdown), react-native-svg (gráfico do dashboard), lucide-react-native (ícones)
- Deploy web: Vercel (`vercel.json`); APK: EAS Build (`eas.json`)

## Estrutura

```text
src/
├── app/
│   ├── (auth)/          login.tsx, register.tsx
│   └── (app)/           chat/, dashboard, exams, materials, history, profile, help, management
├── components/          chat, exams, materials, navigation, notifications, ui
├── contexts/            Auth, Chat, Model, ProfilePicture, PushNotifications, Theme
├── models/              tipos das respostas das APIs
├── services/            AuthService, ChatService, ExamService, MaterialService, DashboardService, ...
└── utils/               validações, tutor do chat, leitura do streaming
tests/                   testes com node:test
scripts/                 checagens de segurança e de autenticação, ZIP do código-fonte
```

## Variáveis de ambiente

Copie `.env.example` para `.env`. Todas as variáveis `EXPO_PUBLIC_*` são embutidas no build e ficam visíveis
para qualquer pessoa: coloque só endereços públicos, nunca senha, token ou chave.

| Variável | Uso |
| --- | --- |
| `EXPO_PUBLIC_AUTH_API` | URL da API Java (login, cadastro, usuário, foto). Local: `http://localhost:8090` |
| `EXPO_PUBLIC_API_URL` | URL da API Python (chat, provas, materiais, dashboard, notificações) |
| `EXPO_PUBLIC_ANDROID_NOTIFICATION_CHANNEL` | Canal Android das notificações; padrão `aprovia-notifications` |

No emulador Android use `10.0.2.2` no lugar de `localhost`; em aparelho físico, o IPv4 da máquina na mesma rede.
A API Python sobe por padrão na porta 5000 (`python app.py`); ajuste `EXPO_PUBLIC_API_URL` para a porta em que ela
estiver rodando.

O perfil `preview` do `eas.json` já define as três variáveis com as URLs de produção.

## Como rodar

Requisitos: Node 22 e as duas APIs acessíveis (locais ou de produção).

```bash
npm ci
cp .env.example .env      # e ajuste as URLs
npx expo start --clear    # Expo Go / emulador
npm run web               # navegador
```

O ditado por voz (`expo-speech-recognition`) e as notificações push precisam de um Development Build:

```bash
npx expo run:android
```

Sem ele, o chat digitado e o TTS continuam funcionando. Na web, o ditado depende do suporte do navegador.

## Testes e verificações

```bash
npm run typecheck        # tsc --noEmit
npm test                 # tests/*.test.mjs (node:test)
npm run security:check   # procura segredos e configurações inseguras
npm run check            # os três acima
npx expo export -p web   # confere o build web
```

Os testes automatizados cobrem validações de formulário, papel (`role`) do token, resolução do tutor do chat,
leitura do streaming e o contrato do dashboard. Não há mocks das APIs: os fluxos completos (login, chat, provas,
materiais) são testados com as APIs acessíveis.

Checagens contra o backend real (criam e apagam um usuário temporário; usam o `.env`):

```bash
node scripts/check-auth-backend.cjs   # cadastro, login, update e exclusão na API Java
node scripts/check-auth-web.cjs       # o mesmo fluxo no navegador (precisa do Playwright e do app web rodando)
```

## Deploy

**Web (Vercel):** o projeto da Vercel importa este repositório. O `vercel.json` roda `expo export -p web`, publica
a pasta `dist` e redireciona todas as rotas para o `index.html` (o `app.json` usa `"web": { "output": "single" }`
porque a rota dinâmica `/chat/[chatId]` não funciona com renderização estática). Configure `EXPO_PUBLIC_AUTH_API`
e `EXPO_PUBLIC_API_URL` nas *Environment Variables* do projeto; como o Expo grava os valores no build, mudar uma
variável exige *Redeploy*.

**Android (APK):**

```bash
npx eas build -p android --profile preview
```

O push no Android usa o `projectId` do EAS (em `app.json`) e o `google-services.json` (FCM).

## Contratos usados

| API | Rotas |
| --- | --- |
| Java | `POST /user/login`, `POST /user/signup`, `GET /user/{id}`, `PUT /user/update`, `DELETE /user/{id}`, `GET/PUT/DELETE /user/{id}/picture` |
| Python | `GET /chats`, `GET /chats/{id}`, `POST /chats/new`, `POST /chats/{id}/add`, `PATCH /chats/{id}/model`, `DELETE /chats/{id}/delete` |
| Python | `GET/POST /exams`, `GET/PUT/DELETE /exams/{id}`, `POST/GET /exams/{id}/answers`, `GET /exams/answers`, `GET /exams/{id}/answers/all` |
| Python | `GET /materials/folders`, `GET /materials`, `GET/PUT/DELETE /materials/{conteudo}/{nome}`, `GET .../download`, `POST /materials/{conteudo}` |
| Python | `GET /dashboard/me`, `POST/DELETE /notifications/tokens` |

Os IDs dos tutores (`llama3` e `qwen2-math`) fazem parte do contrato com a API e não devem ser renomeados.

## Segurança

`.env`, `node_modules`, `.expo`, `dist`, `android`, `ios` e ZIPs ficam fora do git. O app guarda só o perfil
público mínimo e o token (quando "manter conectado" está ativo); a senha nunca é salva. Para gerar um ZIP do
código sem dependências nem `.env`: `python scripts/source-zip.py`.

## Equipe

Allan Deyvison, Beatriz Medeiros e Nickolas Aparecido — Fatec, 6º semestre.
