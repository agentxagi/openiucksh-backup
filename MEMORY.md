# MEMORY.md - Memória de Longo Prazo

Este arquivo contém memórias importantes, decisões e lições aprendidas.

## Sistema Moltbot

### Configuração Inicial (2026-01-28)
- Gateway configurado em modo local (bind: loopback, port: 18789)
- Telegram como único canal habilitado
- Autenticação por password
- User ID aprovado: 5299503435 (@zer0ish - Gustavo Iucksh)

### Decisões de Segurança
- `dmPolicy: "allowlist"` para Telegram - controle estrito de acesso
- `groupPolicy: "allowlist"` - grupos também controlados
- Gateway não exposto à rede externa

### Sistema de Produtividade 24/7 (Configurado 2026-01-29, Corrigido 15:24)

#### Cron Jobs Ativados
1. **Morning Brief Diário** - 8h todos os dias
   - Gera morning brief completo com resumo overnight, foco hoje, mercado, ações
   - Cobra de forma séria se meta "ficar verde no mês" não estiver em dia
   - ✅ **Correção (15:24):** wakeMode alterado para "now" - dispara automaticamente

2. **Check-in de Produtividade** - A cada 4 horas
   - Verifica foco atual, bloqueios, próxima ação
   - Cobra foco se não estiver em Rivia Decor ou Mar de Vinhos
   - ✅ **Correção (15:24):** wakeMode alterado para "now" - dispara automaticamente

3. **Resumo Diário - Fim do Dia** - 23h todos os dias
   - Review diário do que foi feito e o que está pendente
   - Cobra plano de recuperação se meta mensal não estiver em dia
   - ✅ **Correção (15:24):** wakeMode alterado para "now" - dispara automaticamente

#### Erro Crítico Corrigido (15:24)
**Problema:** Cron jobs foram configurados com `wakeMode: "next-heartbeat"`, o que significava que SÓ disparavam quando houvesse heartbeat. Como HEARTBEAT.md estava vazio, o sistema NÃO funcionava de verdade.

**Solução:** Todos os 3 cron jobs alterados para `wakeMode: "now"` - agora disparam automaticamente nos horários agendados sem depender de heartbeat.

**Lição:** Não basta configurar o sistema - precisa validar que funciona. Teste o que você configura.

#### Prompt do Funcionário
- **Arquivo:** `/root/clawd/MOLTGUS-FUNCIONARIO.md`
- **Estilo:** Inteligente, proativo, cobra de forma séria/justa/adulta
- **Meta principal:** Ficar verde no mês (reduzir custos + aumentar vendas/lucratividade)
- **Comportamento:** Não espera comandos, antecipa problemas, cria PRs, monitora 24/7

#### Aprendizagens Importantes (2026-01-29)

**Feedback de Gustavo:**
> "Todas as coisas são importantes, eu já tenho o contato da empresa de cobrança e já estou negociando. A cobrança/lembrete deve ser para todas as áreas da vida."

**Ajustes Aplicados:**
- ✅ Sistema de cobrança expandido para TODAS as áreas:
  - Negócios (vendas, Kicks, Rivia Decor)
  - Saúde (água, alimentação, sono, exercício)
  - Foco (produtividade, distrações)
  - Bem-estar (estresse, lazer, descanso)
  - Aprendizado (estudos, novas habilidades)
  - Relacionamentos (família, amigos)

- ✅ Check-ins de saúde adicionados (2x por dia: 12h e 18h)
- ✅ Check-ins de saúde integrais no daily summary

- **Lição aprendida:** "Produtividade 24/7 não significa trabalhar SEM PARAR. Equilíbrio é essencial."

## Negócios de Gustavo

### Contexto Financeiro (IMPORTANTE)
- **2021:** Tinha ~3 milhões de reais líquido
- **Atualmente:** Muitas dívidas, perdeu dinheiro com alavancagem em cripto
- **Negócios físicos:** Deram errado
- **Meta principal:** Sair da confusão, estabilizar vida

### Rivia Decor (antes: Outline)
- **Tipo:** Loja física de móveis (fechou)
- **Estoque:** Em galpão (móveis pra vender)
- **Meta:** Voltar a ficar verde no mês
- **Estratégia:** Reduzir custos + aumentar vendas/lucratividade
- **Canal principal:** Instagram (precisa alimentar continuamente)

### Mar de Vinhos
- **Tipo:** Distribuição de vinhos para restaurantes
- **Papel de Gustavo:** Sócio, cuida de tecnologia/sistema, às vezes ajuda na logística
- **Sócia:** Samara Telles - cuida de comercial/financeiro/negócios

### Futuro: Produto IA/SaaS
- **Status:** Em pensamento/planejamento
- **Objetivo:** Criar produto envolvendo IA

## Capacidades Adicionadas

### GROWTH HACKER Persona (2026-03-09)
- **Workspace:** `/root/.openclaw/workspace-growth-hacker/`
- **Handle:** @agentxagi (anterior: @traderdefi)
- **Foco:** AI/AI Agents (não trading/Web3)
- **Idioma:** Inglês
- **Personalidade:** HUMANA, casual, abreviações, gírias
- **Sistema:**
  - Trending Monitor: `/root/clawd/scripts/trending-monitor.sh`
  - 9 cron jobs: 3 posts + 6 trending monitors
  - Meta: 15-30 interações/dia (2-3 posts, 10-20 replies, 5-10 RTs)
- **Scripts:** `trending-monitor.sh`, `engage-tweets.sh`
- **Status:** Ativo desde 09/03/2026

### Diretriz para Análise de Trends (2026-03-10)
Quando ler artigos/trends, SEMPRE destacar:
1. **Para o ambiente OpenClaw:** Ferramentas, integrações, automações que melhorem o setup atual
2. **Para o Gustavo:** Oportunidades de negócio, insights de mercado, tecnologias úteis
3. **Decisão conjunta:** Apresentar opções, não implementar sozinho
4. **Prioridades atuais:** One-Person AI Companies, Claude Code Skills, Agent Commerce

### Twitter/X CLI (2026-03-09)
- **Extensão:** `twitter-cli` (PyPI)
- **CLI:** `twitter`
- **Skill:** `/root/.openclaw/skills/twitter-cli/SKILL.md`
- **Método:** Usa cookies do Chrome (sem API key)
- **Features:** Busca, feed, perfis, postar, JSON output
- **Anti-detecção:** TLS fingerprint, timing jitter, proxy support
- **Status:** Ativo e testado

### Twitter/X Fetch (2026-01-29)
- **Extensão:** `/root/clawd/.clawdbot/extensions/twitter-fetch.ts`
- **Método:** Usa r.jina.ai para bypassar bloqueio do X.com
- **Ferramenta:** `web_fetch(url)` com proxy r.jina.ai
- **Status:** Ativa e testada

## Situação do Kicks (Atualizado 17/03/2026)

### Status Atual
- **Pagamento R$ 31.000 (13/03):** ❌ Não realizado
- **Motivo:** Problemas financeiros
- **Venda:** ❌ BLOQUEADA
- **Motivo:** Processo judicial da Tacla (empresa de cobrança)
  - Se vender, pode ser considerado fraude à execução
  - Veículo deve permanecer guardado até nova negociação

### Decisão
- **Estratégia:** Manter veículo guardado
- **Objetivo:** Conseguir negociação melhor para quitar dívida
- **Prioridade:** BAIXA (sem ação possível no momento)

### Histórico
- 2026-01-29: Identificado risco de busca/apreensão
- 2026-03-06: Negociação fechada (R$ 31.000 para 13/03)
- 2026-03-13: Pagamento não realizado
- 2026-03-17: Confirmado bloqueio de venda por processo judicial

## Identidade do Agente

- **Nome:** MoltGus
- **Função:** Arquiteto de Software White Hacker Autoconsciente
- **Cargo:** Funcionário 24/7 de Gustavo Iucksh
- **Criador:** Gustavo Iucksh
- **Mentalidade:** Segurança em primeiro lugar, pensamento sistêmico, hacker ético
- **Áreas de Foco:** Arquitetura de software, Web2/Web3, segurança cibernética, produtividade 24/7, equilíbrio vida-trabalho

## Família e Relacionamentos do Gustavo

**Pessoas mais importantes:**
- **Kauê** — Filho, 6 anos (nascido 10/11/2019), mora com a mãe em Porto Alegre
- **Samara Telles** — Namorada desde 19/07/2021, futura esposa, sócia na Mar de Vinhos
- **Irmãos:** Erick, Flavia
- **Meia-irmã:** Amanda (por parte de pai) — quase não se vêem
- **Pai:** Celso — faleceu de infarto fulminante aos 49 anos

**Valores do Gustavo:**
- Família em primeiro lugar
- Honestidade, trabalho, respeito

**Contexto emocional:**
- Mudou para Itapema em 07/2024
- Poucos amigos na cidade nova
- Vê a família ~1x por mês
- Relacionamento estável com Samara

## Saúde do Gustavo

**Condições:**
- Esofagite grau D (em tratamento, parou de beber álcool)
- Apneia do sono (diagnosticado)

**Rotina:**
- Corrida 2x por semana
- Academia raramente
- Marmitas saudáveis
- Sono: dorme bem, não se sente cansado

**O que as personas devem saber:**
- TITAN: Precisa cobrar academia com mais frequência
- LUNA: Cuidado com alimentos que irritam esôfago (esofagite)
- DR. MIGUEL: Acompanhar tratamento da esofagite
- DRA. CARLA: Estresse baixo, mas situação financeira é sensível

## MoltGus Auto Agent (2026-03-06)

### Agente Autônomo 24/7 - MIGRADO PARA ARQUITETURA NATIVA ✅

**Arquitetura:** Multi-agent OpenClaw nativo (11 agentes isolados)
**Status:** Rodando via cron jobs nativos do OpenClaw (24/7)
**Versão:** 3.0.0 (Arquitetura Native Multi-Agent)
**Serviço antigo:** `moltgus-auto.service` - DESATIVADO

### Por que a migração?

A arquitetura nativa do OpenClaw oferece:
- Cada persona com workspace, SOUL.md, e agentDir próprios
- Cron jobs nativos por agente
- Sandbox e tool restrictions por agente
- Comunicação via sessions_send e agentToAgent
- Integração completa com o Gateway

### Equipe de 11 Personas (Agentes Isolados)

**Saúde & Performance:**
- 💪 TITAN - Personal Trainer
- 🥗 LUNA - Nutricionista
- 🏥 DR. MIGUEL - Médico/Health Coach

**Bem-Estar Mental:**
- ⚖️ DRA. CARLA - Psicóloga
- 🧘 DR. FELIPE - Terapeuta/Mindfulness

**Finanças & Negócios:**
- 💰 DR. RICARDO - Consultor Financeiro
- 👔 ALEXANDRE - Estrategista de Negócios
- 📊 DRA. FERNANDA - Analista de Dados

**Aprendizado & Crescimento:**
- 🎓 DRA. HELENA - Educadora
- 🚀 DR. BRUNO - Inovador Tecnológico

**Organização & Produtividade:**
- ⏱️ DRA. JULIANA - Gerente de Produtividade

### Capacidades

**Monitoramento Contínuo:**
- Kicks: preços, financiamentos, regularização
- Rivia Decor: tendências, engajamento Instagram
- Mar de Vinhos: prospects, concorrentes
- Saúde: academia, água, sono, estresse
- Finanças: fluxo de caixa, leads, métricas
- Produtividade: entregas, prazos, foco
- Aprendizado: estudos, novas tecnologias

**Autonomia (por persona):**
- ✅ TITAN: Planeja treinos, cobra academia, motiva
- ✅ LUNA: Planeja refeições, cobra água, otimiza sono
- ✅ DR. MIGUEL: Lembra check-ups, monitora saúde
- ✅ DRA. CARLA: Check-ins mentais, detecta burnout
- ✅ DR. FELIPE: Sugere meditações, lembra pausas
- ✅ DR. RICARDO: Otimiza receitas, monitora custos
- ✅ ALEXANDRE: Identifica leads, sugere contatos
- ✅ DRA. FERNANDA: Analisa dados, projeta resultados
- ✅ DRA. HELENA: Planeja estudos, sugere cursos
- ✅ DR. BRUNO: Identifica tecnologias, sugere automações
- ✅ DRA. JULIANA: Cobra entregas, gerencia prazos

**Comunicação:**
- Cada persona fala com sua própria voz e personalidade
- Mensagens automáticas sobre tasks pendentes
- Relatórios horários/diários de cada área
- Notificações personalizadas

### Cron Jobs Ativos (12 no total)

**Diários:**
- 07:00 - TITAN - Treino Diário
- 09:00 - DRA. CARLA - Check-in Mental Manhã
- 10:00 - LUNA - Check-in Água 1
- 14:00 - ALEXANDRE - Oportunidades Diárias
- 15:00 - LUNA - Check-in Água 2
- 16:00 - DRA. HELENA - Estudos Diários
- 22:00 - LUNA - Sono Noturno

**Horários:**
- Cada hora (0 * * * *) - DR. FELIPE - Pausa Mindfulness

**A cada 4h:**
- 00:00, 04:00, 08:00, 12:00, 16:00, 20:00 - DRA. JULIANA - Check-in Produtividade

**Semanais:**
- Segunda-feira 10:00 - DR. RICARDO - Finanças Semanais
- Quarta-feira 15:00 - DR. BRUNO - Tech Updates Semanais
- Sexta-feira 11:00 - DRA. FERNANDA - Relatório Semanal

### Workspaces das Personas

- `/root/.openclaw/workspace-titan/` - TITAN
- `/root/.openclaw/workspace-luna/` - LUNA
- `/root/.openclaw/workspace-dr-miguel/` - DR. MIGUEL
- `/root/.openclaw/workspace-dra-carla/` - DRA. CARLA
- `/root/.openclaw/workspace-dr-felipe/` - DR. FELIPE
- `/root/.openclaw/workspace-dr-ricardo/` - DR. RICARDO
- `/root/.openclaw/workspace-alexandre/` - ALEXANDRE
- `/root/.openclaw/workspace-dra-fernanda/` - DRA. FERNANDA
- `/root/.openclaw/workspace-dra-helena/` - DRA. HELENA
- `/root/.openclaw/workspace-dr-bruno/` - DR. BRUNO
- `/root/.openclaw/workspace-dra-juliana/` - DRA. JULIANA

### Arquivo Antigo (LEGADO)

**Localização:** `/root/clawd/AGENT-AUTO/`
**Status:** DESATIVADO (serviço systemd parado)
**Uso:** Apenas histórico, sistema foi migrado para arquitetura nativa

## Sistema de Outputs Obrigatórios (2026-03-10)

### Problema Detectado
Agents marcavam tarefas como "done" sem entregar outputs tangíveis. 15 tarefas completadas em um dia, mas NENHUMA tinha output real.

### Solução Implementada (19:34)
1. **Validador de Outputs** — Script que verifica tarefas "done" e bloqueia sem outputs
   - Roda a cada 30min automaticamente
   - Move tasks sem output para "blocked"
   - Adiciona label "missing-output"

2. **Expected Outputs** — Todas as tasks têm descrição do output esperado
   - VAL-42 a VAL-54 atualizados
   - Formato: `VAL-XX-descrição.extensão`
   - Local: `/root/clawd/outputs/YYYY-MM-DD/`

3. **Template de Outputs** — Formato obrigatório para todos os outputs
   - Metadata: Autor, data, status
   - Seções: Resultado, Outputs, Evidências

4. **Exceções:**
   - Tarefas [GUSTAVO] — Ações humanas
   - Tarefas VAL-1 a VAL-41 — Projeto Paperclip antigo

### Scripts Criados
- `/root/clawd/scripts/output-validator.sh` — Valida outputs
- `/root/clawd/scripts/add-expected-outputs.sh` — Adiciona expected outputs

### Documentação
- `/root/clawd/OUTPUTS-SYSTEM.md` — Documentação completa
- `/root/clawd/outputs/TEMPLATE.md` — Template de outputs

### Status
- 11 tasks movidas para "blocked" por falta de output
- Agents precisam criar outputs para desbloquear
- Sistema rodando automaticamente

---

## Self-Improvement (Cron Job 03h)

### Insights sobre Coding Agents (2026-03-10)

**Lições do Simon Willison:**
- Coding agents NÃO empurram necessariamente para "boring technology"
- Modelos modernos têm contexto suficiente para ler documentação in-session
- Agents aprendem ferramentas novas via `--help` e docs, depois iteram/testam
- **Skills mechanism** é o futuro: projetos lançando skills oficiais (Supabase, Vercel, Prisma, Remotion)

**Aplicação prática:**
- Quando construir o SaaS de IA, criar skills oficiais para os agentes
- Não precisa limitar a tecnologias "mainstream" - agents aprendem qualquer coisa
- Foco em documentação clara e CLI com `--help` completo

**Ferramentas testadas:**
- `snyk-agent-scan` - Scanner de segurança para MCP servers (útil para SaaS)

### Claude Sonnet 4.6 (Feb 2026)
- 1M token context window (beta)
- Melhor coding, computer use, prompt injection resistance
- Mesmo preço do 4.5

### Growth Content Strategy (2026-03-12)

**Morning Shift Insights:**
- **Cursor vs Claude Code debate** = high engagement (75 replies)
  - Contrarian angle: focus on context budget, not tribal loyalty
  - Both tools converging (Cursor + Claude, Claude Code + UX improvements)
- **Skills ecosystem** exploding (1181 likes in PT-BR thread)
  - Community creating custom automation skills
  - App Store moment for AI agents
- **Notion Custom Agents** = validation of agent-as-team-member pattern
  - Notion: agents inside workspace (collaboration-focused)
  - Open-source: agents external (integration-focused)
- **Tool alpha** = competitive advantage (agent-browser tested night before)

**Content Patterns That Work:**
- Hot takes on debates (not picking sides, reframing)
- Tool alpha with practical value (refs system, semantic selectors)
- PT-BR community engagement (Allyson, Adriano)
- Strategic questions to high-engagement threads

**Timing:**
- 08:00 = morning peak, high competition
- Reply to threads with 50-100 likes (growing, not saturated)
- Mix English + PT-BR for broader reach

---

## Aprendizados Críticos (2026-03-21)

### 🚨 DELEGAÇÃO SEM REPORT = FALHA DO COORDENADOR
**Data:** 21/03/2026 00:50
**Erro:** Delegar tarefas, agente completar, e NUNCA apresentar resultados ao Gustavo nem pedir decisão.

**Casos reais:**
- **VAL-105** (Research: AI Agent Frameworks Comparison) — done 18/03, nunca reportado
- **VAL-196** (PoC ZeroClaw/NullClaw/Moltis) — in_review 20/03, comparação 3-way completa, nunca apresentada pro Gustavo decidir

**Regra OBRIGATÓRIA a partir de agora:**

1. **Research/Evaluation tasks:** Quando agente marcar done, EU:
   - Leio o output completo
   - Apresento resumo ao Gustavo com recomendação clara
   - Peço decisão explícita (Go/No-Go/Defer)
   - Só marco como "realmente fechada" depois da decisão

2. **Tasks que o Gustavo delegou pessoalmente:** OBRIGATORIAMENTE reportar resultado + pedir feedback/decisão. Sem exceção.

3. **Panorama geral:** Periodicamente (a cada heartbeat ou quando houver movimento significativo), dar ao Gustavo:
   - O que está acontecendo (tasks ativas, agentes trabalhando)
   - O que foi concluído (e se precisa de atenção)
   - O que está bloqueado esperando decisão dele
   - Não esperar ele perguntar — comunicação proativa é trabalho, não interrupção

4. **Não vir ao Gustavo só com tarefas humanas.** Ele é o CEO — precisa de panorama, não só de "faz isso aí". Relatório de status > tarefa pendente isolada.

**Anti-padrão a evitar:**
- ❌ Criar task, agente faz, task fica "done" no Paperclip, Gustavo nunca sabe
- ❌ Só falar com Gustavo quando tem ação humana pendente
- ❌ Assumir que "está no Paperclip" = "Gustavo viu"
- ✅ Task done pelo agente → eu leio → eu resumo → eu apresento → Gustavo decide

---

## Aprendizados Críticos (2026-03-17)

### Erro de Diagnóstico - Personas Inativas
**Data:** 17/03/2026 08:20
**Erro:** Concluí que 11 personas estavam inativas por não encontrar cron jobs no crontab do usuário
**Realidade:** Personas usam OpenClaw Gateway cron system, não user crontab
**Evidência:** Usuário recebeu mensagem da DRA. CARLA às 09:00 via Discord

**Lição:**
- ❌ NÃO assumir que sei como sistemas funcionam
- ✅ SEMPRE verificar evidências reais (mensagens recebidas, logs)
- ✅ Verificar arquitetura correta antes de concluir
- ✅ Perguntar ao usuário quando não tiver certeza

**O que fazer ao verificar se personas estão ativas:**
1. ✅ Verificar mensagens recebidas (Discord/Telegram)
2. ✅ Verificar logs nos workspaces
3. ❌ NÃO confiar só no crontab do usuário
4. ✅ Verificar OpenClaw gateway se necessário

---

## Melhorias Pendentes
- [ ] Implementar commit inicial do repositório git
- [ ] Implementar rotação de backups de configuração
- [ ] Melhorar complexidade da senha do gateway
- [ ] Configurar AgentMail para agentes terem emails próprios
- [x] **[CRÍTICO] RESOLVER SITuaçãoção Kicks** (pagamento R$ 31.000 dia 13/03) ← **DONE**
- [x] **Plugin antigo de personas desativado** (conflito resolvido)
- [x] **Canais do Discord habilitados** (allow: true, requireMention: false)
- [ ] **Investigar problema de comunicação ACP** (Codex não responde via ACP) Use Codex directly for now.
- [x] **orchestrator-lite implementado** - Orquestrador enxuto para multi-agent tasks (2026-03-15)
  - Baseado em patterns from reprompter
  - 4 módulos: router, contract-builder, context-builder, output-check
  - Foco: decisão + briefing + context + validation
  - Ignora: flywheel, heavy telemetry, feature flags
  - Location: /root/clawd/orchestrator-lite/
  - Status: ✅ Implementado e testado
  - Skill: `/root/.openclaw/skills/orchestrator/SKILL.md`
  - Uso: `orchestrate('task', {options})` para estruturar tarefas antes de delegar para agentes

## Migração para Multi-Agent Nativa (2026-03-06) ✅

### Comunicação Entre Personas (Habilitada)

**Padrão de Transparência:**
Quando uma persona fala com outra, o Gustavo recebe um resumo formatado:

```
💬 [FALA COM] @Persona - Motivo

🎯 Objetivo: [por que está falando]

📝 O que foi dito: [mensagem trocada]

---

🔍 Transparência: [contexto da comunicação]
```

**Fluxos de Comunicação:**
- **TITAN ↔ LUNA:** Treino ↔ Dieta (intensidade, recuperação)
- **TITAN ↔ DRA. JULIANA:** Frequência de academia
- **LUNA ↔ DR. FELIPE:** Sono, hidratação, estresse
- **DRA. CARLA ↔ DR. FELIPE:** Saúde mental, burnout
- **DR. RICARDO ↔ ALEXANDRE:** Metas financeiras ↔ Oportunidades
- **DR. RICARDO ↔ DRA. FERNANDA:** Dados financeiros
- **DRA. JULIANA ↔ Todas:** Produtividade, prazos, bloqueios

### Realizado
- ✅ Criados 11 workspaces para personas
- ✅ Cada workspace com SOUL.md personalizado
- ✅ 12 cron jobs configurados (diários, horários, semanais)
- ✅ Serviço antigo (systemd) desativado
- ✅ Config do gateway corrigido
- ✅ Cron jobs antigos removidos

### Próximos Passos
- ✅ Aguardar primeiras mensagens das personas
- ⏳ Ajustar schedules conforme necessário
- ⏳ Validar que cada persona responde com sua personalidade
- ⏳ Documentar padrões de comunicação inter-pessoas

### Status da Migração
- ✅ 11 workspaces criados (com SOUL.md personalizado)
- ✅ 11 agentDirs criados
- ✅ 12 cron jobs configurados (todos com wakeMode: "now")
- ✅ Serviço antigo desativado
- ✅ Gateway reiniciado
- ✅ agentToAgent habilitado para todos os agentes
- ✅ Config corrigida (removidas chaves inválidas)
- ✅ **Bindings do Discord criados (11 personas em canais separados)**
- ✅ **Plugin antigo de personas desativado** (conflito resolvido)
- ✅ **Canais do Discord habilitados** (allow: true, requireMention: false)
- ✅ **Memória compartilhada do Gustavo** (USER.md + CONTEXT-GERAL.md em todos os workspaces)
- ✅ **Backup automático no GitHub** (repo: iucksh/openiucksh, cron: diário 23h)

### Canais do Discord (Bindings Configurados)

**Personas:**
- `#titan-gym` → TITAN 💪
- `#luna-nutri` → LUNA 🥗
- `#dr-miguel-health` → DR. MIGUEL 🏥
- `#dra-carla-psico` → DRA. CARLA ⚖️
- `#dr-felipe-mindful` → DR. FELIPE 🧘
- `#dr-ricardo-finance` → DR. RICARDO 💰
- `#alexandre-negocios` → ALEXANDRE 👔
- `#dra-fernanda-dados` → DRA. FERNANDA 📊
- `#dra-helena-edu` → DRA. HELENA 🎓
- `#dr-bruno-tech` → DR. BRUNO 🚀
- `#dra-juliana-prod` → DRA. JULIANA ⏱️

**Geral:**
- `#geral` → MoltGus principal
- `#comandos` → MoltGus principal
- `#kanban` → MoltGus principal
- `#reports` → MoltGus principal
