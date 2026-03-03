# POTENCIALIZANDO O MEGA BRAIN
## Guia Completo para Maximizar o Uso do Sistema

> **Versão:** 1.3.0
> **Idioma:** Português
> **Público:** Usuários do Mega Brain (Community e Pro)

---

## O QUE É O MEGA BRAIN?

O Mega Brain é um sistema de gestão de conhecimento baseado em Inteligência Artificial, construído sobre o [Claude Code](https://claude.ai/claude-code). Ele transforma materiais de especialistas — vídeos, PDFs, transcrições, podcasts, cursos — em conhecimento estruturado, acionável e rastreável.

**Resultado final:** Playbooks, esquemas de DNA e agentes clones que raciocinam com base em evidências reais.

**Para quem é:** Empreendedores solo e pequenos times que querem operacionalizar a expertise acumulada em dezenas de cursos, mentores e recursos.

---

## PILARES DO SISTEMA

O Mega Brain opera em três pilares interdependentes:

| Pilar | Função | Ativação |
|-------|--------|----------|
| **Pipeline de Conhecimento** | Ingere e processa materiais brutos | `/ingest`, `/process-jarvis` |
| **Base de Conhecimento** | Armazena insights com rastreabilidade | Automático após processamento |
| **Sistema de Agentes** | Raciocina e delibera com o conhecimento | `/ask`, `/conclave`, `/debate` |

---

## PIPELINE DE CONHECIMENTO

### Como Funciona

```
MATERIAL BRUTO → INGEST → PROCESSO (5 FASES) → CONHECIMENTO ESTRUTURADO
```

### As 5 Fases do JARVIS

| Fase | Nome | O que acontece |
|------|------|----------------|
| 1 | **Chunking** | Divide o conteúdo em segmentos semânticos |
| 2 | **Resolução** | Identifica pessoas, conceitos e entidades |
| 3 | **Extração** | Extrai frameworks, insights e regras práticas |
| 4 | **Síntese** | Consolida narrativas por tema |
| 5 | **Compilação** | Gera dossiê e playbook prontos para uso |

### Fontes Suportadas

| Tipo | Comando | Exemplo |
|------|---------|---------|
| YouTube | `/ingest [URL]` | `/ingest https://youtube.com/watch?v=xxx` |
| Arquivo local | `/ingest [PATH]` | `/ingest /Downloads/playbook.pdf` |
| Google Drive | `/ingest [URL Drive]` | `/ingest https://docs.google.com/...` |
| Já processado + pipeline | `/ingest [URL] --process` | Ingestão e processamento em sequência |

---

## SCHEMA DE DNA (5 CAMADAS DE CONHECIMENTO)

Todo conhecimento extraído é estruturado em 5 camadas hierárquicas:

| Camada | Nome | Descrição | Exemplo |
|--------|------|-----------|---------|
| L1 | **Filosofias** | Crenças fundamentais e visão de mundo | "Volume resolve tudo" (Hormozi) |
| L2 | **Modelos Mentais** | Frameworks de pensamento e decisão | Value Equation, 80/20 |
| L3 | **Heurísticas** | Regras práticas e atalhos de decisão | "Se taxa < 20%, revisar oferta" |
| L4 | **Frameworks** | Metodologias estruturadas e processos | Script de fechamento, Funil de vendas |
| L5 | **Metodologias** | Implementações passo a passo | Processo completo de onboarding |

> 💡 **DICA:** Cada insight extraído é rastreado até a fonte original (arquivo, linha, contexto). Isso garante que você possa verificar a origem de qualquer afirmação.

---

## SISTEMA DE AGENTES

### Tipos de Agentes

| Tipo | Camada | Função | Ativação |
|------|--------|--------|----------|
| **JARVIS** | L0 | Orquestrador do sistema | Automático |
| **Conclave** | L1 | Deliberação multi-perspectiva | `/conclave` |
| **Boardroom** | L2 | Debates C-Level estratégicos | Threshold ≥10 insights |
| **Minds** | L3 | Clones mentais de especialistas | Pipeline Fase 5.2 |
| **Cargo** | L4 | Papéis funcionais (Vendas, Marketing, Ops) | Threshold ≥5 insights |

### Agentes Mind Clone Disponíveis

| Especialista | ID | Área |
|-------------|-----|------|
| Alex Hormozi | `alex-hormozi` | Ofertas, crescimento, aquisição |
| Cole Gordon | `cole-gordon` | Fechamento, vendas high-ticket |
| Jeremy Haynes | `jeremy-haynes` | Marketing, lançamentos |
| Jeremy Miner | `jeremy-miner` | Vendas, psicologia do comprador |
| The Scalable Company | `the-scalable-company` | Escala, operações |

> 📌 **NOTA:** Os Minds ficam mais precisos conforme mais materiais do especialista são processados. Recomenda-se pelo menos 3-5 materiais por especialista antes de usar o clone.

---

## COMANDOS ESSENCIAIS

### Comandos do Dia a Dia

| Comando | Função | Quando Usar |
|---------|--------|-------------|
| `/jarvis-briefing` | Status do sistema e health score | Toda sessão — início obrigatório |
| `/ingest [fonte]` | Ingestão de novo material | Ao receber conteúdo novo |
| `/process-jarvis` | Processar material pelo pipeline | Após ingestão |
| `/scan-inbox` | Ver arquivos pendentes de processamento | Verificar backlog |
| `/save` | Salvar estado da sessão atual | Antes de encerrar |
| `/resume` | Retomar sessão anterior | Ao iniciar nova sessão |

### Comandos de Inteligência

| Comando | Função | Quando Usar |
|---------|--------|-------------|
| `/ask [id] "[pergunta]"` | Consultar agente específico | Dúvidas técnicas de especialista |
| `/conclave "[decisão]"` | Debate multi-agente | Decisões estratégicas importantes |
| `/debate [agentes] "[tema]"` | Debate entre papéis específicos | Análise de trade-offs |
| `/extract-dna [especialista]` | Criar clone mental | Após processar múltiplos materiais |
| `/rag-search "[consulta]"` | Busca semântica na base | Pesquisa na base de conhecimento |

### Comandos de Gestão

| Comando | Função |
|---------|--------|
| `/setup` | Configurar chaves de API e ambiente |
| `/agents` | Ver status de todos os agentes |
| `/loops` | Ver loops abertos e pendências |
| `/system-digest` | Diagnóstico completo do sistema |
| `/verify` | Verificar integridade do trabalho atual |

---

## ESTRATÉGIAS PARA POTENCIALIZAR O USO

### 1. Regra do Volume Mínimo por Especialista

**Antes** de criar um clone mental ou esperar insights de alto valor, processe no mínimo:

- **3 materiais** → Clone básico funcional
- **5 materiais** → Clone com boa fidelidade
- **10+ materiais** → Clone de alta precisão

```
/ingest [material-1] --process
/ingest [material-2] --process
/ingest [material-3] --process
/extract-dna [especialista]  ← Agora sim
```

### 2. Diversificar Perspectivas no Conclave

O Conclave é mais poderoso quando a base de conhecimento é diversa. Para maximizar:

| Mínimo Recomendado | Resultado |
|-------------------|-----------|
| 1 especialista | Conclave básico (confiança ~40-60%) |
| 3 especialistas | Conclave com perspectivas variadas (confiança ~65-80%) |
| 5+ especialistas | Conclave de alta confiança (confiança ~80%+) |

```
/conclave "Devo aumentar meu preço de R$2.997 para R$4.997?"
```

O Conselho delibera com evidências da sua base de conhecimento. Quanto maior a base, mais precisa a deliberação.

### 3. Usar `/jarvis-briefing` Como Ritual de Início

Inicie **toda sessão** com `/jarvis-briefing` para:
- Ver o health score do sistema
- Identificar materiais pendentes no inbox
- Verificar quais agentes estão prontos
- Detectar gaps na base de conhecimento

### 4. Processar em Lote com `/jarvis-full`

Para máxima eficiência ao processar vários materiais de uma vez:

```
/jarvis-full
```

Isso executa o pipeline completo: ingestão → processamento → enriquecimento, em sequência automática.

### 5. Construir Contexto antes de Perguntar

Ao consultar um agente, contextualize a pergunta:

**❌ Pergunta vaga:**
```
/ask alex-hormozi "Como aumentar vendas?"
```

**✅ Pergunta com contexto:**
```
/ask alex-hormozi "Tenho 50 leads/mês, taxa de fechamento de 15%, ticket de R$3k. 
O que devo priorizar para dobrar a receita nos próximos 90 dias?"
```

### 6. Estratégia de Processamento por Prioridade

Processe materiais na ordem de relevância estratégica:

```
1. Materiais internos (sua empresa, seus processos)
2. Especialista principal (ex: Alex Hormozi para vendas)
3. Especialistas complementares
4. Materiais de referência
```

---

## FLUXO DE TRABALHO RECOMENDADO

### Semana 1: Fundação

```
Dia 1-2: Configuração
  /setup
  /jarvis-briefing

Dia 3-5: Ingestão inicial
  /ingest [material-1] --process
  /ingest [material-2] --process
  /ingest [material-3] --process

Dia 6-7: Validação
  /jarvis-briefing
  /rag-search "principais frameworks extraídos"
```

### Semana 2-4: Expansão

```
Continuar ingestão de materiais
/extract-dna [especialista] (quando tiver 3+ materiais)
/conclave "[primeira decisão estratégica]"
```

### Uso Contínuo (Semanal)

```
Segunda: /jarvis-briefing + /scan-inbox
Quarta: /process-jarvis (materiais acumulados)
Sexta: /conclave "[decisão da semana]"
```

---

## CONFIGURAÇÃO AVANÇADA

### Chaves de API e Suas Funções

| Chave | Função | Impacto sem ela |
|-------|--------|-----------------|
| `OPENAI_API_KEY` | Transcrição Whisper | Pipeline bloqueado para vídeos |
| `VOYAGE_API_KEY` | Embeddings semânticos (Busca Semântica por Relevância — RAG) | Busca menos precisa |
| `GOOGLE_CLIENT_ID` | Importação do Google Drive | Sem acesso a Drive |

Para configurar:
```
/setup
```

### Camadas do Sistema (L1, L2, L3)

| Camada | Conteúdo | Status no Git |
|--------|----------|---------------|
| **L1** (Community) | Engine, templates, hooks, skills, CLI | Rastreado (pacote npm público) |
| **L2** (Pro) | Base de conhecimento populada, clones mentais, pipeline | Premium (rastreado) |
| **L3** (Personal) | Seus materiais, sessões, configuração de ambiente | Apenas local (no .gitignore) |

---

## CASOS DE USO PRÁTICOS

### Caso 1: Consulta Estratégica de Vendas

**Cenário:** Você quer saber como melhorar sua taxa de fechamento.

```
1. Verificar status: /jarvis-briefing
2. Consultar especialista: /ask cole-gordon "Taxa de fechamento atual 18%. 
   Ticket R$4.997. Como melhorar para 25-30%?"
3. Validar com conselho: /conclave "Mudar abordagem de fechamento 
   de challenger para consultivo?"
```

### Caso 2: Decisão de Precificação

**Cenário:** Você quer decidir entre dois pontos de preço.

```
/conclave "Lançar produto a R$2.997 ou R$4.997? 
Base atual: 200 leads/mês, taxa de conversão 8%, 
CAC (Custo de Aquisição de Cliente) atual R$350"
```

O Conselho delibera em 4 fases:
1. Fundamento constitucional (princípios base)
2. Debate entre papéis (Gestor de Receita — CRO, Diretor Financeiro — CFO)
3. Crítico metodológico (valida o raciocínio)
4. Sintetizador (recomendação final com confiança %)

### Caso 3: Construir Playbook para Novo Processo

**Cenário:** Você quer criar um playbook de onboarding.

```
1. Ingira materiais relevantes:
   /ingest [curso-onboarding] --process
   /ingest [processo-interno.pdf] --process

2. Extraia conhecimento:
   /extract-knowledge "onboarding clientes"

3. Gere o playbook:
   /ask pipeline-master "Crie playbook de onboarding baseado 
   nos materiais processados sobre [tema]"
```

---

## BOAS PRÁTICAS

### Para Qualidade de Extração

- ✅ Use materiais completos (não fragmentos)
- ✅ Prefira transcrições sobre resumos
- ✅ Inclua materiais de perspectivas diferentes sobre o mesmo tema
- ✅ Processe materiais cronologicamente (mais antigo → mais recente)
- ❌ Não processe materiais duplicados (confunde o sistema)
- ❌ Não ignore os metadados de pessoa/tipo ao ingerir

### Para Sessões Produtivas

- ✅ Sempre inicie com `/jarvis-briefing`
- ✅ Use `/save` antes de encerrar cada sessão
- ✅ Use `/resume` ao iniciar sessão nova para continuidade
- ✅ Contextualize todas as perguntas para agentes
- ❌ Não faça múltiplas perguntas simultâneas ao Conclave
- ❌ Não ignore o score de confiança do Conclave (< 60% = decisão humana necessária)

### Para Gestão da Base de Conhecimento

- ✅ Verifique o inbox regularmente com `/scan-inbox`
- ✅ Processe materiais em lotes temáticos
- ✅ Use `/rag-search` antes de fazer perguntas para validar o que existe na base
- ✅ Mantenha o JARVIS atualizado com novos materiais mensalmente

---

## RESOLUÇÃO DE PROBLEMAS COMUNS

| Problema | Causa Provável | Solução |
|----------|----------------|---------|
| Clone mental responde com baixa precisão | Poucos materiais processados | Adicionar mais materiais do especialista |
| Conclave com confiança < 60% | Base de conhecimento insuficiente | Processar mais materiais antes de deliberar |
| Pipeline travado | Falta de `OPENAI_API_KEY` | `/setup` para configurar chave |
| Skills não ativando automaticamente | Índice desatualizado | Reiniciar sessão do Claude Code |
| Hook com falha | Python 3 não está no PATH | Verificar instalação do Python |

---

## PRÓXIMOS PASSOS

Após dominar o básico, evolua para:

1. **Criar agentes customizados** — `/create-agent` para papéis específicos da sua empresa
2. **Configurar sua empresa** — Popular `agents/sua-empresa/` com estrutura organizacional
3. **Missões automáticas** — `/mission-autopilot` para execução zero-interrupções
4. **Benchmark** — `/benchmark` para comparar sua base de conhecimento com melhores práticas

---

## RECURSOS RELACIONADOS

- [Quick Start — Do zero ao primeiro insight](../QUICK-START.md)
- [Guia de Chaves de API](API-KEYS-GUIDE.md)
- [Arquitetura de Camadas](LAYERS.md)
- [Pipeline Completa v4](pipeline-completa-v4.md)
- [Protocolo de Logging do JARVIS](jarvis-logging-protocol.md)

---

> 💡 **DICA FINAL:** O Mega Brain cresce com o uso. Cada material processado, cada sessão do Conclave, cada pergunta feita aos agentes enriquece a base de conhecimento. A consistência no uso semanal é o que separa resultados medianos de resultados extraordinários.

---

*Mega Brain v1.3.0 — AI Knowledge Management System*
