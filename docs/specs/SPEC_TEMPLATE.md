# 📝 Spec Enxuta: [Nome da Funcionalidade]

**Status:** Em Definição | Em Execução | Concluída  
**Contexto Afetado:** Chat / Finanças / Compras / Rotinas / Infraestrutura

---

## 1. Objetivo e Valor Prático
Em 2 ou 3 linhas, qual problema real do dia a dia esta entrega resolve na Aimee Web/PWA.

## 2. Escopo e Limites
* **Dentro do escopo:** Lista curta e objetiva do que será implementado.
* **Fora do escopo:** O que explicitamente NÃO será feito nesta entrega para evitar dispersão.

## 3. Contratos e Arquitetura Multi-Agente
* **Schemas Zod (`src/models/index.ts`):** Novos campos, payloads de API ou outputs estruturados.
* **Roteamento / Agente / Skill:** Qual agente especialista ou `IntentRouter` trata a intenção, qual subset mínimo de tools recebe e qual `Skill` executa a regra no Firestore.
* **Rotas / UI:** Endpoints BFF (`/api/*`) e views/hooks afetados no cliente PWA.

## 4. Edge Cases e Resiliência
1. Falha de rede / rate limit / timeout de IA (fallback gracioso ou `CircuitBreaker`).
2. Dados ausentes, inválidos ou permissão negada no Firestore.
3. Comportamento mobile/PWA (ex.: payload grande, offline parcial ou erro de entrada).

## 5. Critérios de Aceite
- [ ] Contratos Zod validando entrada e saída sem duplicação de tipos.
- [ ] Testes unitários da Skill/lógica crítica passando no `vitest`.
- [ ] `lint` e `build` (Client + Server) verdes sem regressões.
- [ ] Mudanças estruturais absorvidas nos manuais mestres ao concluir.
