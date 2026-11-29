# 🗺️ AGENTS.md — Ponto de Entrada Contextual & Fluxo de Engenharia

Este documento é a raiz do ecossistema da **Aimee** (assistente pessoal de IA para Web/PWA focada em rotinas do dia a dia) e o ponto de entrada obrigatório para agentes cognitivos e engenheiros antes de inspecionar ou alterar código.

---

## 🌐 Mapa Documental (Fonte Única da Verdade)

```mermaid
graph TD
    AGENTS[🎯 docs/AGENTS.md] --> ARCH[🏗️ docs/MASTER_ARCHITECTURE.md]
    AGENTS --> DOMAINS[🧠 docs/MASTER_DOMAINS_AND_CONTRACTS.md]
    AGENTS --> ROADMAP[🗺️ docs/specs/ROADMAP_AIMEE_V3.md]
    AGENTS --> SPEC[📝 docs/specs/SPEC_TEMPLATE.md]

    ARCH --> UIUX[🎨 docs/UI_UX_GUIDELINES.md]
    ARCH --> PIPE[⚡ docs/pipelines/automation_and_scripts.md]

    DOMAINS -.-> ARCH
    ROADMAP -.-> SPEC
```

| Documento | Caminho | Prioridade | Propósito Principal |
| :--- | :--- | :--- | :--- |
| **AGENTS.md** | `docs/AGENTS.md` | **Crítica** | Portal raiz, limites de domínio, regras operacionais e fluxo de implementação. |
| **MASTER_ARCHITECTURE.md** | `docs/MASTER_ARCHITECTURE.md` | **Crítica** | BFF Fastify, rotas REST, Vision/CircuitBreaker, repositórios Firestore e Orquestração Multi-Agente. |
| **MASTER_DOMAINS_AND_CONTRACTS.md** | `docs/MASTER_DOMAINS_AND_CONTRACTS.md` | **Crítica** | Fonte única de schemas Zod (`src/models/index.ts`), Skills puras, InsightEngine e contratos de domínio. |
| **UI_UX_GUIDELINES.md** | `docs/UI_UX_GUIDELINES.md` | **Alta** | Padrões visuais Web/PWA mobile-first, Flatten Depth, Anti-Slop e `motion/react`. |
| **ROADMAP_AIMEE_V3.md** | `docs/specs/ROADMAP_AIMEE_V3.md` | **Alta** | Direcionamento ativo de evoluções (Multi-Agentes, alertas proativos PWA e análises periódicas). |
| **SPEC_TEMPLATE.md** | `docs/specs/SPEC_TEMPLATE.md` | **Alta** | Modelo padrão de **Spec Enxuta** antes de novas funcionalidades ou refatorações complexas. |
| **automation_and_scripts.md** | `docs/pipelines/automation_and_scripts.md` | **Média** | Build paralelo, hooks (`.husky`) e sincronização de ambiente (Vercel). |

---

## 2. Foco do Produto e Bounded Contexts

A **Aimee** é uma assistente pessoal Web/PWA para gestão prática do cotidiano, organizada em cinco contextos delimitados:

1. **Aimee Core & Chat (`src/domain/intelligence`, `src/server/llm`, `src/client/pages/ChatView.tsx`)**: Roteamento de intenções, orquestração multi-agente/multi-provedor, entrada multimodal (texto, voz e OCR de cupons) e auditoria de tokens.
2. **Finance & Wallet (`src/client/pages/FinanceView.tsx`)**: Controle de receitas, despesas, metas financeiras e leitura automática de notas fiscais.
3. **Shopping & Despensa (`src/client/pages/ShoppingView.tsx`)**: Listas dinâmicas de compras, modo mercado, estoque doméstico e busca de mercados próximos.
4. **Calendar & Routines (`src/client/pages/RoutinesView.tsx`)**: Tarefas recorrentes, hábitos diários e sincronização com Google Calendar.
5. **Config & Identity (`src/client/pages/SettingsView.tsx`)**: Preferências de perfil, persona da assistente, compartilhamento familiar e aparência.

---

## 3. Fluxo de Implementação Alinhado (Spec Enxuta ➔ Multi-Agente ➔ Verificação)

1. **Spec Enxuta (`docs/specs/`)**: Para toda nova funcionalidade ou mudança estrutural, crie uma spec curta baseada em `docs/specs/SPEC_TEMPLATE.md` definindo objetivo, o que está fora de escopo, contratos Zod, edge cases e critérios de aceite.
2. **Contratos & Domínio (`src/models/index.ts` e `src/domain/`)**: Atualize primeiro os schemas Zod (SSOT), regras puras nas `Skills` e validações no `ValidationService`.
3. **Agentes, BFF & UI (`src/server/` e `src/client/`)**:
   - Mantenha escopo isolado por domínio: cada intenção conversacional deve mapear para seu domínio, subset mínimo de tools e Skill correspondente.
   - Mantenha componentes React modulares, responsivos (mobile-first PWA) e usando apenas Tailwind CSS e `motion/react`.
4. **Testes de Domínio (`vitest`)**: Cubra regras de negócio críticas, contratos Zod e fluxos de decisão nas Skills.
5. **Verificação Estrita**: Execute sempre `lint_applet` e `compile_applet` (ou `npm run lint` e `npm run build`) antes de concluir qualquer entrega.
6. **Fechamento & Higiene**: Assim que a spec for implementada e validada, absorva mudanças permanentes de contrato/arquitetura em `MASTER_ARCHITECTURE.md` ou `MASTER_DOMAINS_AND_CONTRACTS.md` e remova a spec transitória para evitar acúmulo de planos mortos.

---

## 4. Regras Operacionais e Anti-Patterns

* **Leitura Obrigatória**: Consulte `docs/MASTER_DOMAINS_AND_CONTRACTS.md` antes de alterar entidades, schemas ou persistência Firestore, e `docs/MASTER_ARCHITECTURE.md` antes de criar/alterar rotas ou provedores de IA.
* **Economia de Tokens**: Não releia arquivos já carregados na mesma rodada; faça buscas direcionadas com `grep` ignorando `node_modules`, `dist/` e `dist-server/`.
* **Sem Mock Data em Persistência**: Toda gravação e consulta de usuário deve passar pelos repositórios reais em `src/infrastructure/repositories/` (herdando `BaseRepository`).
* **Single Source of Truth (Zod)**: Schemas e types residem exclusivamente em `src/models/index.ts`. Nunca crie definições duplicadas.
* **Foco Web/PWA**: Não introduza complexidade de jogos, lojas nativas ou modos kiosk fora do escopo da assistente diária.
