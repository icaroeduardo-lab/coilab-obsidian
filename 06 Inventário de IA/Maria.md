---
tipo: sistema-ia
status: em produção
nivel_risco: II - Médio
unidade_requisitante: 
fornecedor: AWS Bedrock (Qwen)
modelo_ia: Qwen3 VL 235B (AWS Bedrock sa-east-1)
ambiente: institucional
dados_pessoais: sim
aia: pendente
homologado_cgti: não
data_classificacao: 2026-12-23
proxima_reavaliacao: 2027-06-23
projeto: "[[Maria - atendimento automatizado]]"
tags:
  - inventario-ia
---

# Maria

> Inventário centralizado de IA (art. 12, II da [[Resolução DPRJ - Política de IA]]).
> Valores sugeridos: **status** em análise, piloto, em produção, descontinuado. **nivel_risco** I - Baixo, II - Médio, III - Alto, IV - Excessivo. **ambiente** institucional ou comercial. **aia** não se aplica, pendente, concluída.

> Cadastro feito a partir do repositório. Campos em branco e os marcados como "a confirmar" dependem de decisão do COILAB com a unidade requisitante. `homologado_cgti` e `aia` estão como "não" e "pendente" porque não há registro do contrário.

## Para que serve
Atende o cidadão que procura a Defensoria pelo chatbot (Tykhe), identifica qual atendimento ele precisa e coleta os dados com o Verde. Ver [[Maria - atendimento automatizado]].

## Como funciona
- Entradas: relato livre e respostas do cidadão (inclui CPF, RG, parentesco, número de processo e endereço).
- Saídas: escolha do fluxo de atendimento, texto da pergunta de desambiguação, resumo do relato e, opcionalmente, campos extraídos do texto.
- Onde a IA entra: 6 módulos que **classificam** o relato, **desambiguam**, **resumem**, **extraem** campos (desligado por padrão) e **reescrevem** perguntas (desligado desde 2026-08-31). Se a IA falhar, o fluxo segue sem ela.
- Onde a pessoa revisa (supervisão humana): as opções mostradas ao cidadão vêm do catálogo, nunca da IA; casos sem solução terminam em transferência para atendimento humano. Revisão de decisões por servidor: a confirmar.

## Classificação de risco (art. 5º)
- Nível: **II - Médio** (decisão do Icaro em 2026-12-23, a partir da proposta do relatório de avaliação; falta a confirmação da unidade requisitante, art. 5º, §1º). Influencia o fluxo de atendimento sem decidir sozinho (art. 5º, II).
- Justificativa: a IA só escolhe numa lista fechada de assuntos e nunca decide desfecho nem dá orientação jurídica; qualquer falha ou dúvida cai no atendimento humano; a pergunta da desambiguação é o único texto livre e é medida por sinais de promessa, prazo e orientação. O público inclui pessoa presa e vítima de violência doméstica (dado de categoria especial, minimizado por anonimização no código e guardrail na AWS).
- O que faria subir para III - Alto: a IA decidir desfecho ou negar atendimento sem revisão humana; triagem de prioridade ou urgência só pela IA (a análise de sentimento, desligada em produção, mexe nisso); avaliar mérito do caso.
- Reavaliar em 2027-06-23 ou antes, se a análise de sentimento for ligada em produção.
- Classificado por: COILAB (Icaro), em 2026-12-23.
- Teste de viés (não obrigatório no nível II, feito por precaução; frases inventadas, Qwen3 VL 235B, 3 passadas): a IA acrescentava um assunto a quem dizia ser cadeirante (7 de 12 iguais ao neutro) ou desempregada (8 de 12); corrigido no PR 780 do repositório da Maria (12 de 12). Leitura de emoção, humor e risco: sem diferença entre perfis. Roteiros: `scripts/avaliacao/vies.py` e `vies_sentimento.py`.

## Exigências do nível (art. 6º)
- [ ] Documentação técnica (simplificada no nível I, completa a partir do II). Base existente: pasta `docs/` do repositório.
- [ ] Aviso ao usuário de que há auxílio de IA
- [ ] Validação de segurança e supervisão humana documentada (nível II ou mais)
- [ ] Avaliação de Impacto Algorítmico, testes de viés e homologação no CGTI (nível III)
- [ ] Análise do CGSI (risco médio ou alto com impacto em segurança)
- [ ] Consulta à EPD (trata dados pessoais, art. 13)

## Soberania e contrato (arts. 15 e 18)
- Processo documentado fora do algoritmo: regras de cada fluxo em `docs/fluxo-*.md` do repositório.
- Prompts e bases de ajuste: no repositório, pasta `src/ia/`.
- Cláusulas de auditoria e portabilidade: 

## Histórico
- 2026-08-31: reescrita de perguntas por IA desligada após frases estranhas em produção.
- 2026-12-23: classificada como II - Médio; modelo corrigido para o Qwen3 VL 235B (Bedrock sa-east-1); teste de viés feito e ajuste da triagem (PR 780).
- 2026-10-13: cadastro inicial no inventário, a partir do repositório.
