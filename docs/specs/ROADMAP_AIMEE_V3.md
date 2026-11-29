# 🗺️ Roadmap Estratégico: Aimee V3 (Web/PWA & Multi-Agente)

**Status:** 📋 Direcionamento Ativo (Foco Exclusivo: Assistente Pessoal Web/PWA para Rotinas Diárias)

---

## 🎯 Visão Geral
Com a fundação V2 estabilizada, o processamento multimodal de cupons fiscais concluído (Etapa 12) e a base documental higienizada, a evolução da Aimee concentra-se em tornar as interações diárias no **Web/PWA** mais assertivas, rápidas, rastreáveis e proativas — sem dispersão para lojas nativas móveis ou modos kiosk.

---

## ✅ Base Concluída Recentemente (Absorvida na Arquitetura)
* **Processamento Multimodal de Cupons (OCR + Vision)**: Upload/câmera no PWA com compressão local via Canvas, endpoint `/api/vision` com `gemini-2.5-flash` + `zodToJsonSchema`, proteção por `CircuitBreaker` e lançamento automático em Finanças/Compras.

---

## 🚀 Próximas Frentes Prioritárias

### 1. Arquitetura Multi-Agente no Chat (Supervisor + Especialistas)
*Objetivo: Aumentar assertividade, reduzir custo/latência de tokens e garantir rastreabilidade por domínio.*
* **Supervisor / Roteador (`IntentRouter`)**: Evoluir o roteamento para classificar intenções simples e compostas (ex.: *"Gastei R$ 50 no mercado e agende dentista amanhã"*), disparando especialistas em paralelo quando necessário.
* **Agentes Especialistas Isolados**: Separar prompts e subsets mínimos de tools para `FinanceAgent`, `ShoppingAgent`, `RoutineAgent` e `CompanionAgent`, evitando saturação de ferramentas em uma única chamada.
* **Auditoria por Domínio**: Registrar no `UsageRepository` qual agente/contexto consumiu os tokens para observabilidade e controle de custo.

### 2. Alertas Proativos no PWA (Push & Triggers de Rotina)
*Objetivo: Avisar o usuário no momento certo sobre vencimentos, compras e compromissos sem depender de comando manual.*
* **Web Push (FCM + Service Worker)**: Notificações nativas no navegador/PWA instalado para contas próximas do vencimento, tarefas delegadas ou itens críticos da despensa.
* **Sugestões Contextuais no Chat**: Resumos curtos de início de dia integrando agenda, pendências e orçamento.

### 3. Briefing Periódico e Memória de Preferências (InsightEngine)
*Objetivo: Fechar o ciclo semanal com inteligência determinística apoiada por linguagem natural.*
* **Resumo Semanal Automatizado**: Compilação determinística de gastos, taxa de poupança e rotinas concluídas via `InsightEngine` e `FinanceSkill`.
* **Preferências Domésticas**: Uso estruturado de restrições alimentares, metas e categorias frequentes para recomendações mais assertivas no chat.
