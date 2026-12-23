---
tipo: sistema-ia
status: em análise
ia_avaliada: Qwen3 VL 235B no AWS Bedrock (sa-east-1)
uso_pretendido: classificar o relato, desambiguar e resumir no atendimento da Maria
nivel_risco: II (sugestão, a confirmar com a COILAB)
avaliado_por: rascunho do Claude para o COILAB
data_avaliacao: 2026-12-22
decisao: pendente
tags:
  - inventario-ia
  - avaliacao
---

# Avaliação - Qwen3 no Bedrock sa-east-1 (Maria)

Exemplo de preenchimento do [[Modelo - Ficha de avaliação de IA candidata]]. Ambiente: [[Ambiente - AWS Bedrock (sa-east-1)]]. Uso: [[Maria]]. Fonte: repositório da Maria (`docs/ia.md`, README). **Rascunho, nada aprovado.**

| # | Requisito | Artigo | Evidência encontrada | Resultado | Responsável |
|---|---|---|---|---|---|
| 1 | Ambiente institucional, sem treino | 2º, III, e 8º, III | Qwen roda dentro da região e a função de execução só autoriza Qwen in-region; sentimento usa projeto de retenção zero. Conta da DPRJ e termos de treino não confirmados | a confirmar | COILAB e CGSI |
| 2 | Não é risco excessivo | 7º | As opções mostradas vêm do catálogo, não da IA; caso sem solução vai a atendimento humano | atende | COILAB e unidade |
| 3 | Explicabilidade e supervisão humana | 2º, IX e X, e 3º, II | Supervisão: falha da IA cai em valor seguro e o fluxo segue. Revisão por servidor e explicação ao assistido: não encontrei | a confirmar | Unidade e COILAB |
| 4 | Viés testado; AIA se alto | 3º, III, e 6º, III | Há medição de acerto (66 casos), não de viés; `aia: pendente` | não atende | COILAB |
| 5 | Segurança e CGSI | 3º, VI, e 11 | Nenhum parecer do CGSI no cofre | a confirmar | CGSI |
| 6 | LGPD e EPD | 3º, V, e 13 | `docs/ia.md` proíbe ajuste fino com conversa real sem base legal e EPD; gravação de conversa desligada em produção até decisão de retenção e RIPD (#649). Parecer da EPD: não encontrei | a confirmar | EPD e COILAB |
| 7 | Intercambiável, documentado, aberto | 15 | Modelo trocável por `BEDROCK_MODEL_ID` (já trocou Haiku por Qwen); prompts no repositório; Qwen é aberto; regras em `docs/fluxo-*.md`. Manual para servidores: não encontrei | atende (manual a confirmar) | COILAB e equipe |
| 8 | Contrato com LGPD, auditoria e portabilidade | 18 | Cláusulas em branco no inventário | a confirmar | Contratos e COILAB |
| 9 | CGTI e inventário | 11 e 12, II | `homologado_cgti: não`; ficha da Maria existe com campos em branco | não atende | CGTI e COILAB |
| 10 | Aviso de IA e contestação | 6º, I, e 17 | Não encontrei aviso nos fluxos nem canal de contestação | não atende | COILAB e comunicação |

**Placar:** 2 atendem, 3 não atendem, 5 a confirmar. **Decisão:** pendente; não dá para afirmar que é IA institucional até fechar os itens 1, 5, 6 e 8.
