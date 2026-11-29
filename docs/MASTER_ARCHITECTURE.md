# 🏗️ MASTER_ARCHITECTURE.md — Servidor, Repositórios, Infraestrutura de Dados e Implantação (Geração 2.0)

Este documento consolidado serve como a especificação de engenharia definitiva do ecossistema backend e da infraestrutura de persistência de dados da **Aimee**. Ele governa a operação do servidor BFF (Backends for Frontends), o motor de banco de dados NoSQL, a injeção de dependências e a esteira de conteinerização.

---

## 🚀 1. Arquitetura Geral do Backend (O Servidor BFF)

O backend da Aimee é projetado como uma fortaleza isolada e segura (BFF) baseada no microframework **Fastify**. Ele blinda e gerencia de forma centralizada as chaves de API restritas e tokens de provedores externos (Google Workspace, OpenAI, DeepSeek, Firebase Admin), garantindo que credenciais faturadas permaneçam invisíveis ao cliente Web/PWA.

### 📐 Estrutura de Diretórios Unificada
```bash
├── server.ts                    # Bootstrap do Fastify, Middlewares e integração com SPA Vite
├── api/
│   └── index.ts                # Handler de transposição para funções Serverless (Vercel Edge)
├── dist-server/
│   └── server.js                # Bundle autossuficiente compilado via esbuild
└── src/
    ├── server/
    │   ├── CircuitBreaker.ts    # Proteção de resiliência (CLOSED / OPEN / HALF_OPEN) para chamadas de IA
    │   ├── container.ts         # Registro do Container DI (Dependency Injection) via tsyringe
    │   ├── firebaseAdmin.ts     # Configuração e boot seguro do Firebase Admin SDK
    │   ├── googleAuth.ts        # Gerenciamento de credenciais e tokens do Google OAuth2
    │   ├── middlewares.ts       # Rate limiters, logs estruturados e sanitizações Zod
    │   ├── routes.ts            # Mapeador de endpoints REST de APIs
    │   ├── services/
    │   │   ├── EmailService.ts  # Serviço de mensageria SMTP transacional
    │   │   └── VisionService.ts # Extração multimodal (OCR) de cupons fiscais via Gemini Vision
    │   ├── tools/
    │   │   └── AimeeTools.ts    # Declarações estruturadas de Function Calling
    │   └── llm/                 # Camada Hermética dos Motores Gerativos de IA
    │       ├── ILLMProvider.ts  # Contrato/Interface canônica dos Provedores LLM
    │       ├── AimeeOrchestrator.ts # Controlador centralizador de processamento e fallback
    │       ├── GeminiAdapter.ts # Adapter oficial do SDK `@google/genai`
    │       ├── DeepSeekAdapter.ts # Adapter para modelos DeepSeek
    │       └── OpenAICompatibleAdapter.ts # Suporte para motores compatíveis OpenAI
    └── infrastructure/
        └── repositories/        # Classes de acesso a dados Firestore que estendem o BaseRepository
```

---

## 🧩 2. Inversão de Controle e Injeção de Dependência (DI)

Para garantir desacoplamento técnico, testabilidade e separação de interesses (SoC), o backend utiliza a biblioteca **tsyringe** (`reflect-metadata`) para realizar inversão de controle na pasta `/src/server/container.ts`.

*   **Singletons Gerenciados**: Serviços altamente concorrentes ou que exigem cache interno quente de conexões são cadastrados como instâncias únicas (`container.registerSingleton`):
    *   `AimeeOrchestrator`: Controlador intelectual dos provedores de IA.
    *   `EmailService`: Gerenciador smtp transacional.
    *   `GoogleAuth`: Centralizador de credenciais OAuth.
    *   `UsageRepository`: Repositório de registro de tokens.
*   **A Fratura Arquitetural Resolvida**: A UI do cliente no e-mail / browser interage via endpoints REST comuns, enquanto a resolução de classes no backend utiliza injeção automática de dependência via decoradores `@inject` e `@injectable`, minimizando instanciamentos imperativos repetitivos.

---

## 🔌 3. Contratos de APIs e Rotas REST (`/api/*`)

O barramento de rotas exposto pelo Fastify roteia o fluxo em portas seguras sob o prefixo `/api` em `/src/server/routes.ts`:

### A. AI Central Hub (`POST /api/ai`)
*   **Propósito**: Recebe os prompts de conversação natural do usuário.
*   **Validação**: Validação física de payload imposta via middleware com o esquema `aiRequestSchema`.
*   **Rate Limiting**: Bloqueio rígido de no máximo 10 requisições por minuto por endereço de IP para mitigar abusos financeiros de cota de inteligência.
*   **Carga Comum (JSON)**:
    ```json
    {
      "prompt": "Vendi o armário por R$ 350",
      "history": [],
      "persona": "funny",
      "provider": "gemini",
      "userId": "uid_777"
    }
    ```

### B. Conexão do Google OAuth e Callback (`GET /api/auth/google/url|callback`)
*   **Propósito**: Realiza a autenticação de contas do Google Workspace mantendo segredos ocultos:
    *   `/auth/google/url`: Retorna o endereço oficial de login solicitando offline access (`access_type: 'offline'`) e escopo de escrita em calendários (`calendar.events`).
    *   `/auth/google/callback`: Recebe o código temporário, troca-o por tokens ativos de acesso/refresh e despacha uma mensagem de janela protegida (`window.postMessage`) transferindo o JWT criptografado para o cliente SPA na interface Web de origem.

### C. Sincronização do Calendário (`POST|PUT|DELETE /api/calendar/events`)
*   **Propósito**: Manipulação de compromissos fisicamente integrados à Google Calendar:
    *   `POST /api/calendar/events`: Insere eventos.
    *   `PUT /api/calendar/events/:id`: Ajusta datas e descrições.
    *   `DELETE /api/calendar/events/:id`: Remove compromissos.

### D. Proxy de Geolocalização (`GET /api/location/nearby-markets`)
*   **Propósito**: Gateway seguro conectado à Google Places API. Recebe dados de latitude/longitude do cliente PWA, executa a busca de mercados e responde com insumos limpos.
*   **Segurança**: Impede o vazamento e exploração direta da chave de API do Google Maps, restrita no servidor backend (`config.google.mapsApiKey`).

### E. Processamento Multimodal de Cupons (`POST /api/vision`)
*   **Propósito**: Recebe payload Base64 de foto de cupom fiscal (validado via `VisionRequestSchema`), aciona o `VisionService` protegido pelo `CircuitBreaker` e utiliza `gemini-2.5-flash` com `zodToJsonSchema(ReceiptExtractionSchema)` para extração determinística de itens e valor total, gravando automaticamente em `TransactionRepository` e concluindo tarefas correspondentes em `TaskRepository`.
*   **Resiliência**: Após 3 falhas consecutivas, o `CircuitBreaker` abre por 30 segundos retornando HTTP `503` com erro tratado para degradação graciosa no PWA.

### F. Telemetria de Erros do Cliente (`POST /api/logs`)
*   **Propósito**: Captura erros não tratados e logs operacionais do cliente React SPA, registrando-os de forma estruturada no servidor.

---

## 🧠 4. Orquestração e Adapters Polimórficos de LLM

O `AimeeOrchestrator` centraliza e arbitra as decisões gerativas de IA de forma polimórfica, isolando as especificidades das APIs comerciais atrás da assinatura conceitual uniforme `ILLMProvider`:

```mermaid
graph TD
    IN[Requisição REST /api/ai] --> ORCH[AimeeOrchestrator]
    ORCH --> CHOOSE{Provedor Selecionado?}
    
    CHOOSE -->|gemini| GEM_AD[GeminiAdapter.ts]
    CHOOSE -->|deepseek| DS_AD[DeepSeekAdapter.ts]
    CHOOSE -->|openai / outros| OA_AD[OpenAICompatibleAdapter.ts]

    GEM_AD --> CALL_SDK[Executa chamada à LLM remota]
    DS_AD --> CALL_SDK
    OA_AD --> CALL_SDK
    
    CALL_SDK --> RESP[Retorna texto gerado + metadados de tokens]
    RESP --> LOG_US[Usa o UsageRepository para salvar os logs de Token]
    LOG_US --> OUT[Retorna resposta estruturada para o cliente]
```

*   **Padrão de Adapters**:
    *   `GeminiAdapter`: Conector oficial de ponta ao SDK `@google/genai` utilizando chaves nativas do sistema.
    *   `DeepSeekAdapter`: Motor focado em raciocínio, operando em modo JSON nativo configurado.
    *   `OpenAICompatibleAdapter`: Wrapper flexível para gpt-4o-mini ou qualquer outro gateway compatível.
*   **Gestão de Persona**: Mescla dinamicamente o prompt do usuário com diretrizes sistêmicas em `AimeePrompts.getSystemPrompt(persona)` para impor limites operacionais rígidos sobre tom, precisão factual e regras de concisão no retorno.

---

## 🗄️ 5. Infraestrutura de Persistência e Repositórios (Firestore)

Aimee adota a herança estrutural da classe genérica base **`BaseRepository`** localizada sob `/src/infrastructure/repositories` para prover agnosticismo de banco de dados à camada de domínio.

### 🛡️ Isolamento Físico de Dados (Tenant Isolation)

Para garantir segurança total de regras e privacidade em conformidade com as diretrizes da LGPD/GDPR, os dados estão distribuídos em duas categorias geográficas de caminhos no Cloud Firestore:

1.  **Subcoleções de Usuário (User Subcollections)**:
    *   *Mapeamento*: `users/{userId}/transactions`, `users/{userId}/tasks`, `users/{userId}/shopping_items`.
    *   *Propósito*: Garante isolamento estrito. Se o usuário deletar sua conta, uma única chamada recursiva varre e expurga os dados de forma definitiva utilizando a árvore aninhada do `userId`.
2.  **Coleções Globais / Compartilhadas (Global Collections)**:
    *   *Mapeamento*: `users` (Perfis estruturados base), `monitor_events` (Cache centralizado de eventos minerados no Brasil).

```mermaid
sequenceDiagram
    autonumber
    participant App as Client / Backend Core
    participant Repo as TransactionRepository (Hereditário)
    participant Base as BaseRepository (Abstrator Core)
    participant Auth as Firebase Auth SDK
    participant DB as Cloud Firestore NoSQL

    App->>Repo: create(payload, customUserId?)
    Repo->>Base: Super.create(payload, customUserId?)
    
    Note over Base: Resolve ID de Usuário Autenticado
    Base->>Auth: Obter uid ativo (auth.currentUser.uid)
    Auth-->>Base: Retorna 'uid_123' (ou lança erro se deslogado)

    alt Possui Schema de Validação (Zod)
        Base->>Base: Valida payload fundindo { ...payload, userId: 'uid_123', createdAt }
        Note over Base: schema.parse()
        alt Validação Falha (Zod Error)
            Base-->>App: Lança erro de validação (ZodError mapeado)
        end
    end

    Base->>Base: sanitizeData(payload) (exclui propriedades undefined)
    Base->>Base: Resolve caminho dinâmico ('users/uid_123/transactions')
    
    Base->>DB: addDoc() com serverTimestamp() para createdAt e updatedAt
    DB-->>Base: Retorna referencial de documento com ID gerado ('doc_abc')
    Base-->>App: Retorna 'doc_abc' como resultado da criação
```

---

## 📑 6. Classe Base e Métodos Genéricos (`BaseRepository.ts`)

A assinatura abstrata unifica tratamentos de concorrência, higienização de nulos e carimbos de data/hora (`serverTimestamp()`):

*   **`create(data, customUserId?)`**: Mapeia e resolve caminhos dinâmicos no Firestore, removendo variáveis declaradas com valor `undefined` (incompatíveis com gravações estritas do Firestore) através do helper `sanitizeData()`.
*   **`update(id, data, customUserId?)`**: Modifica parcialmente atributos do nó de dados, gerando carimbos do updatedAt e validando de forma fragmentada no Zod através do construtor `.partial()`.
*   **`delete(id, customUserId?)`**: Destrói fisicamente o nó associado.
*   **`getById(id, customUserId?)`**: Extrai dados hidratando o objeto com o identificador persistente `id` no objeto final.
*   **`list(constraints[], customUserId?)`**: Mapeia consultas adicionando as restrições canônicas de escaneamento (`where()`, `orderBy()`, `limit()`).

### Tabela de Repositórios Especializados

| Repositório Classe | Caminho do Firestore (Collection Path) | Schema de Validação | Finalidade e Particularidades |
| :--- | :--- | :--- | :--- |
| **`TaskRepository`** | `users/{userId}/tasks` | `HouseholdTaskSchema` | Controla hábitats, check-ins e recorrências de rotinas. |
| **`TransactionRepository`** | `users/{userId}/transactions` | `TransactionSchema` | Orquestrador de fluxo de caixa familiar (receitas e despesas). |
| **`ShoppingRepository`** | `users/{userId}/shopping_items` | `ShoppingItemSchema` | Consolida despensas e listas inteligentes de compras. |
| **`ProfileRepository`** | `users` (Global) | `UserProfileSchema` | Perfis gerais de usuários, com suporte customizado do Google OAuth. |
| **`MonitorEventRepository`** | `monitor_events` (Global) | `MonitorEventSchema` | Cache global de eventos colhidos. Gravações transacionais em lote. |
| **`UsageRepository`** | `users/{userId}/usage` | `LLMUsageSchema` | Controle cumulativo e auditoria de faturamento de IA. |
| **`ChatRepository`** | `users/{userId}/chatHistory` | `ChatMessageSchema` | Histórico permanente de conversações e insights ativos do chat da Aimee. |
| **`ConfigRepository`** | `config` (Global) | `GlobalConfigSchema` | Configurações globais de provedores de IA e avatar da Aimee. |
| **`EventRepository`** | `users/{userId}/events` | `FamilyEventSchema` | Registros e lembretes de eventos de rotina integráveis com Google Calendar. |
| **`EventMonitorConfigRepository`** | `users/{userId}/monitor_config` | `EventMonitorConfigSchema` | Preferências do monitoramento inteligente de novos eventos externos no Brasil. |

---

## ☁️ 7. Implantação Híbrida e Gateway Serverless

O backend em monorepo da Aimee suporta dois fluxos operacionais nativos em produção para garantir máxima versatilidade e resiliência financeira de hospedagem:

### A. Fluxo Serverless Completo (`/api/index.ts` via Vercel Edge)
Para diminuir custos de infraestrutura stateful ininterrupta, as requisições principais podem ser executadas como funções Serverless de Borda:
*   **Lazy Loading de Módulos (Bootstrap Tardio)**: Para neutralizar o atraso inicial de carregamento (Cold Start), o handler na borda expõe os pacotes canônicos sem invocar o ecossistema Firebase Admin ou IA logo de início. Na recepção da primeira chamada, o validador confere uma instância na memória quente. Caso resida vazia, invoca de forma dinâmica assíncrona o loop `initServer()`, injetando registros do container, rotas e extensions de segurança (`@fastify/cors`, `@fastify/middie`).

### B. Fluxo de Container Dedicado Estado-Fixo (`/dist-server/server.js` via Cloud Run / Docker)
Para cenários de alto tráfego concorrente e sessões persistentes, o projeto é empacotado como um motor stateful contínuo:
*   **Esteira de Build via esbuild**: O script de build transpila o servidor TypeScript compilando-o em um arquivo autossuficiente em JavaScript ES Modules (`/dist-server/server.js`).
*   **Vantagem Crítica**: Ao concatenar módulos locais no bundle síncrono e utilizar resoluções nativas de ES Modules, anulam-se dependências de tempo de execução, otimizando caminhos no container e maximizando a velocidade de boot na porta dedicada (`3000`).

---

## ⚠️ 8. Riscos Técnicos e Salvaguardas

1.  **Latência de Cold Start no Serverless**: Chamadas interrompidas por longos intervalos de desuso sofrem atraso no primeiro bootstrap de container devido ao tempo de carga modular.
    *   *Mitigação*: Implementação de disparos cron automáticos simplificados (Heartbeat/Keep-Alive) que acionam um endpoint vazio de integridade (`GET /api/health`) a cada 10 minutos para garantir que a memória permaneça quente.
2.  **O Limite de 500 Escritas em Lote (Firestore Batches)**: Tentativas de gravar eventos minerados massivos que extrapolem o limite absoluto do Firestore SDK geram falhas fatais em massa.
    *   *Mitigação*: O motor em `MonitorEventRepository` fraciona o agrupamento original em sub-chamadas dinâmicas restritas a no máximo 100 itens simultâneos de gravação.
3.  **Incompatibilidade de Ambiente do Firebase Admin no Backend**: Consultas sistêmicas do Fastify invocando serviços NoSQL sem credenciais ativas causam loops em blocos catch e transações congeladas.
    *   *Mitigação*: Uso mandatório de `firebase-admin` na injeção de conexões do servidor backend, contornando restrições básicas aplicadas apenas ao Firebase Web Client.

---

## 🛠️ 9. Barramento de Inteligência e Function Calling (AI Tools)

Para permitir que a Aimee interaja proativamente com a vida do usuário de forma útil e estruturada, o sistema conta com um **Barramento de Ferramentas** centralizado no backend, definido no manifesto de IA `/src/server/tools/AimeeTools.ts`.

### A. Fluxo de Execução da Tool
Quando um prompt do usuário é enviado à `/api/ai`, o `AimeeOrchestrator` fornece o arranjo de definições canônicas de ferramentas (`allAimeeTools`) ao modelo Gemini (ou outro adapter polimórfico). Se a IA interpreta que o usuário expressou uma intenção transacional, ela opta por uma chamada estruturada de função (Function Call), que é interceptada pelo orquestrador e processada no backend acionando o repositório adequado.

```mermaid
sequenceDiagram
    participant User as Usuário (Chat React)
    participant Orch as AimeeOrchestrator
    participant LLM as Gemini Studio API
    participant Tools as Event / Transaction Repository

    User->>Orch: "Vendi a mesa por R$300"
    Orch->>LLM: Envia Prompt + Definições em 'allAimeeTools'
    LLM-->>Orch: Retorna requisição de Function Calling 'addTransaction({amount: 300, type: "income", description: "Venda da mesa"})'
    Orch->>Tools: Executa chamada de persistência síncrona
    Tools-->>Orch: Retorna sucesso/resultado estruturado
    Orch-->>User: "Perfeito! Registrei a venda da mesa de R$300 no seu caixa familiar"
```

### B. Mapeamento de Ferramentas Ativas

Todas as declarações usam classes de tipo estrito do `@google/genai` (ex: `Type.OBJECT`, `Type.NUMBER`) para assegurar conformidade semântica com o compilador:

1.  **`addTransaction`**: Registra receitas/despesas em `TransactionRepository`.
2.  **`addShoppingItems` / `updateShoppingItems` / `removeShoppingItems`**: Adiciona, altera e gerencia itens na despensa orquestrada por `ShoppingRepository`.
3.  **`addFinancialGoal` / `updateFinancialGoal`**: Administra objetivos e taxas de poupança no `FinancialGoalSchema`.
4.  **`addHouseholdTask` / `updateHouseholdTask`**: Insere e modifica checklists de tarefas domésticas monitoradas por `TaskRepository`.
5.  **`addFamilyEvent` / `updateFamilyEvent` / `removeFamilyEvent`**: Planeja, ajusta e gerencia compromissos integrados ao Google Calendar através de `EventRepository`.
6.  **`getFinancialInsights`**: Aciona diagnósticos estatísticos preditivos estruturados de economia do `InsightEngine`.

### C. Diretriz de Evolução Multi-Agente (Supervisor ➔ Especialistas)
Para maximizar assertividade, reduzir o consumo de tokens e garantir rastreabilidade por domínio no chat, novas evoluções da orquestração devem segmentar `allAimeeTools` por agente especialista (`FinanceAgent`, `ShoppingAgent`, `RoutineAgent`, `CompanionAgent`) sob coordenação do `IntentRouter` e `AimeeOrchestrator`, mantendo cada agente restrito ao seu contexto de dados e ao seu subset mínimo de ferramentas.
