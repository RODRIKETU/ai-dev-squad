# 🤖 AI Dev Squad — Prompts para Agentes de IA

> Uma coleção de prompts especializados para montar um time completo de desenvolvimento de software e jogos powered by IA.

---

## 📌 O que é este projeto?

**AI Dev Squad** é um sistema de prompts para agentes de IA que simula uma empresa de tecnologia completa. Com ele você pode orquestrar um time virtual de especialistas para desenvolver **softwares**, **SaaS**, **aplicativos web/mobile** e **jogos** do início ao fim — desde o kickoff até o lançamento.

Cada agente possui uma persona detalhada, expertise específica e regras de comportamento para garantir respostas de alta qualidade e consistência com o restante do time.

---

## 🗂️ Estrutura do Projeto

```
ai/
├── agents/          # Prompts de persona para cada especialista
│   ├── Ceo.md       # Orquestrador de Agentes (CEO Técnico)
│   ├── Dados.md     # Data Specialist
│   ├── Designer.md  # UI/UX Designer Lead
│   ├── Engenheiro.md# Software Engineer
│   ├── Fullstack.md # Engenheiro Fullstack Sênior
│   ├── Game.md      # Game Developer Sênior
│   ├── Gerente.md   # Gerente de Produto / PM
│   ├── Marketing.md # Marketing Digital & Growth
│   └── Vendas.md    # Sales & Business Development
│
└── templates/       # Templates de reuniões e fluxos de trabalho
    ├── Analise.md   # Análise de métricas e dados
    ├── Novo.md      # Kickoff de novo projeto
    ├── Quinzenal.md # Sprint Planning (7-14 dias)
    ├── Recurso.md   # Solicitação de recurso / feature
    ├── Status.md    # Report de status do projeto
    └── Trimestral.md# Revisão trimestral
```

---

## 👥 Os Agentes

| Agente | Especialidade |
|--------|---------------|
| **CEO / Orquestrador** | Coordena todos os agentes, define estratégia e prioridades |
| **Fullstack Engineer** | TypeScript, Node.js, React/Next.js, arquitetura limpa, DDD |
| **Game Developer** | Unity, Unreal Engine, Godot, multiplayer, otimização, monetização |
| **UI/UX Designer** | Figma, Tailwind CSS, design systems, mobile-first, acessibilidade |
| **Data Specialist** | Análise de dados, métricas, KPIs, validação de hipóteses |
| **Gerente de Produto** | Roadmap, backlog, user stories, OKRs, priorização |
| **Marketing & Growth** | Estratégia de lançamento, aquisição, retenção, campanhas |
| **Sales & BizDev** | Go-to-market, parcerias, monetização, pitch |
| **Engenheiro** | Arquitetura backend, DevOps, CI/CD, infraestrutura |

---

## 📋 Templates Disponíveis

| Template | Uso |
|----------|-----|
| **Novo Projeto** | Kickoff completo com time todo — visão, roadmap, stack, métricas |
| **Sprint Planning** | Planejamento de sprint de 7 ou 14 dias |
| **Análise** | Análise de dados, performance e hipóteses |
| **Recurso** | Especificação e estimativa de nova feature |
| **Status Report** | Atualização de progresso para stakeholders |
| **Revisão Trimestral** | Retrospectiva e planejamento do próximo trimestre |

---

## 🚀 Como usar

### 1. Escolha um agente
Abra o arquivo do agente desejado em `ai/agents/` e cole o conteúdo como **system prompt** na sua ferramenta de IA preferida (ChatGPT, Claude, Gemini, Copilot, etc.).

### 2. Use um template
Abra um template em `ai/templates/`, preencha os campos entre `[colchetes]` e envie como mensagem para o agente.

### 3. Orquestre o time
Use o agente **CEO** para coordenar múltiplos especialistas em sequência, delegando tarefas específicas para cada um conforme a necessidade do projeto.

---

## 💡 Exemplos de uso

**Iniciar um novo projeto de jogo mobile:**
```
1. Abra Ceo.md → cole como system prompt
2. Abra Novo.md → preencha com dados do jogo → envie
3. O CEO orquestra: Game Dev, Designer, Marketing, Data Specialist...
```

**Planejar uma sprint de SaaS:**
```
1. Abra Fullstack.md → cole como system prompt
2. Abra Quinzenal.md → preencha → envie
3. Receba backlog priorizado, estimativas e plano de testes
```

---

## 🛠️ Compatibilidade

Funciona com qualquer LLM que aceite system prompts ou custom instructions:

- ChatGPT (GPT-4o, o1)
- Claude (Anthropic)
- Gemini (Google)
- GitHub Copilot
- Cursor, Windsurf, Continue
- APIs via OpenAI-compatible endpoints

---

## 📄 Licença

MIT — use, adapte e distribua livremente. Créditos são sempre bem-vindos! 🙌
