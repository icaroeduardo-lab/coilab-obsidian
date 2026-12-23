---
tipo: normativo
orgao: DPRJ
assunto: Checklist de aplicação da Resolução 1415 aos projetos com IA
status: vigente
atualizado_em: 2026-12-22
tags:
  - normativo
  - ia
  - checklist
---

# Checklist - Resolução 1415 por projeto

Uma linha por exigência de [[Resolução DPRJ - Política de IA]]. Use em cada projeto com IA, junto do [[Modelo - Projeto com IA (ciclo da Resolução 1415)]]. Estudo: [[Resolução 1415 - guia de estudo]].

Legenda: ✅ atendido · 🟡 parcial · ❌ falta · ❔ não verificado · ➖ não se aplica.
**Só marquei o que li.** Maria: li o repositório `maria-langgraph-pp` (README, `docs/ia.md`, `docs/gravacao-da-conversa.md`) e o cadastro em `06 Inventário de IA`. Petição IA: só li as notas do cofre e o treinamento de 02/12; o código não estava acessível. Visor Maria: só tenho a memória do projeto; o repositório não estava acessível. Petições com templates: só a proposta de 22/12, sem código.

| # | Exigência (artigo da 1415) | Maria | Petição IA | Visor Maria | Petições com templates |
|---|---|---|---|---|---|
| 1 | Classificar o risco com a COILAB no início e reavaliar (art. 5º) | 🟡 inventário sugere nível II, com dúvida entre II e III; `nivel_risco` em branco | ❌ sem cadastro no inventário | ❌ sem cadastro | ❌ proposta prevê nível III provável; não registrado |
| 2 | AIA, testes de viés e auditoria, se nível III (art. 6º, III) | ❌ `aia: pendente`; há medições de acerto da IA em `docs/ia.md`, não de viés | ❔ | ❔ | ❌ prevista na proposta |
| 3 | Documentação técnica e validação de segurança, nível II+ (art. 6º, II) | 🟡 `docs/` do repositório é extensa; validação de segurança não registrada | ❔ | ❔ | ❌ |
| 4 | Consulta ao EPD e LGPD desde a concepção (arts. 3º V e 13) | 🟡 `docs/ia.md` proíbe ajuste fino com conversa real sem base legal e EPD; gravação da conversa (#649) segue desligada em produção até decidir retenção, acesso e RIPD | ❔ | ❔ | ❌ prevista |
| 5 | Homologação no CGTI e análise do CGSI, risco médio/alto (art. 11) | ❌ `homologado_cgti: não` | ❔ | ❔ | ❌ |
| 6 | IA institucional para dado protegido, nunca comercial (art. 8º II e III) | 🟡 Bedrock; inventário diz ambiente institucional; sentimento usa projeto com retenção zero (README). Conta e contrato da DPRJ: não confirmado | ❔ | 🟡 Bedrock em sa-east-1 (memória); só texto de PRs, sem dado de assistido | ❌ prevista (Bedrock em conta da DPRJ) |
| 7 | Supervisão humana, IA sem decisão final (arts. 2º X e 7º I) | ✅ opções vêm do catálogo, não da IA; falha da IA cai em valor seguro; caso sem solução vai a atendimento humano. Revisão por servidor: a confirmar | 🟡 a Defensora confere o sumário antes de gerar a petição (treinamento 02/12) | ✅ humano sempre revisa e publica (memória) | ❌ prevista |
| 8 | Aviso de que há IA (art. 6º I) | ❌ não encontrei texto de aviso nos fluxos nem em `docs/`; inventário marca como pendente | ❔ | ❔ | ❌ prevista (marca na minuta) |
| 9 | Validação humana e responsabilidade do signatário (arts. 8º I e 9º) | ➖ a Maria não gera peça | 🟡 mesma trava do item 7; aviso na tela não verificado | ➖ | ❌ prevista |
| 10 | Contestação e revisão humana pelo site (art. 17) | ❌ não encontrei canal; a Maria triageia o assistido | ❔ | ➖ | ➖ a decidir (produto é do defensor) |
| 11 | Desacoplamento do modelo (art. 15, I) | ✅ modelo por variável `BEDROCK_MODEL_ID`; já trocou Haiku por Qwen em homologação | ❔ | 🟡 modelo fixo no workflow (memória) | ❌ prevista (modelo no banco) |
| 12 | Prompts e bases como patrimônio da DPRJ (art. 15, II) | ✅ prompts no repositório (`src/maria/ia/`) | ❔ | ✅ prompts no repositório (memória) | ❌ |
| 13 | Preferência por open-source (art. 15, III) | 🟡 homologação em Qwen; produção em Haiku (README, `docs/ia.md`) | ❔ | ❌ Claude | ❌ |
| 14 | Lógica documentada em manual de servidor (art. 15, IV) | 🟡 `docs/fluxo-*.md`; manual para servidores não encontrado | 🟡 treinamento de 02/12 (usuário) | ❔ | ❌ prevista |
| 15 | Portabilidade em contrato e formatos abertos (art. 18) | ❌ cláusulas em branco no inventário | ❔ | ❔ | ❌ prevista |
| 16 | Inventário centralizado de IA (art. 12, II) | 🟡 `06 Inventário de IA/Maria.md` com campos em branco | ❌ `sistema_ia` vazio e sem ficha | ❌ sem ficha | ❌ |
| 17 | Incidente reportado ao EPD (art. 10) | 🟡 alarmes e avisos no Telegram para a equipe; rito até o EPD não encontrado | ❔ | ❔ | ❌ |
| 18 | Letramento em até 60 dias para novos agentes (art. 16) | 🟡 trilha existe no cofre; controle de quem concluiu não encontrado | ❔ | ❔ | ❌ |

## O que falta primeiro (sugestão)
0. Fechar a [[Alinhamentos de governança de IA (fase 0)|fase 0]] (decisões únicas) para os itens abaixo não se repetirem em cada projeto.
1. Classificar o risco de Maria, Petição IA e Visor Maria e preencher as fichas do inventário (itens 1 e 16).
2. Decidir com a EPD a retenção e a base legal da gravação de conversas (item 4).
3. Aviso de IA e canal de contestação da Maria (itens 8 e 10).
4. Levar Maria e Petição IA ao CGTI com a AIA (itens 2 e 5), se forem nível III.

## Como manter
Atualize a coluna do projeto a cada etapa do ciclo e anote a data na ficha do inventário. Marque ✅ só com evidência (link, arquivo, ata).
