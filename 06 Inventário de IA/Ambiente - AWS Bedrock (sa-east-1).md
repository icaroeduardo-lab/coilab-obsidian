---
tipo: sistema-ia
status: em análise
ambiente: institucional
servico: AWS Bedrock
regiao: sa-east-1 (São Paulo)
modelos: Qwen3 (aberto, dentro da região)
aprovado_cgti: não
data_decisao: 
tags:
  - inventario-ia
  - homologacao
---

# Ambiente - AWS Bedrock (sa-east-1)

Exemplo de preenchimento do [[Modelo - Homologação de ambiente de IA]]. Avaliação do modelo: [[Avaliação - Qwen3 no Bedrock sa-east-1 (Maria)]]. Rascunho de 2026-12-22: só o que consta no repositório da Maria (`docs/ia.md`, README). **Nada abaixo foi aprovado.** Usado hoje por [[Maria]].

## 1. Ficha do serviço
- Serviço, região e conta: Bedrock em `sa-east-1`; conta da DPRJ **a confirmar**.
- Modelos e onde processam: a homologação da Maria usa o Qwen3 VL 235B dentro da região e a função de execução só autoriza modelos Qwen dentro da região. O Haiku 4.5 só existe em `sa-east-1` por perfil `global.`, que pode processar em outra região; por isso não entra neste ambiente (`docs/ia.md`).
- Retenção: a classificação de sentimento usa o projeto Bedrock `sentimento-zdr`, de retenção zero (README, #712). Retenção da conta em sa-east-1: `none` (era `inherit`), fixada em 22/12/2026, 16h04, pelo Icaro; log de invocação do Bedrock desligado. O Sonnet 5.5 do Visor (perfil `global.`) segue funcionando com `none`, processa fora da região e **não pode receber dado pessoal**.
- Treino pelo fornecedor: **a confirmar** nos termos do serviço.
- Contrato e cláusulas: **a confirmar**.

## 2. Controles
- Guardrail `maria-anonimizar-entrada` (id `yf9eljyyeljm`, versão 1): mascara nome, endereço, telefone, e-mail, CPF, RG e número de processo na entrada; testado com frases inventadas em português.
- Trava da conta (`put-enforced-guardrail-configuration`, configId `bflaekuu7r5p`, 22/12/2026): vale para Converse e InvokeModel em sa-east-1, exceto o Titan de embeddings (`amazon.titan-embed-text-v2:0`), que não aceita guardrail e foi excluído em 23/12. Modelos de embedding e rerank não aceitam guardrail: a aplicação anonimiza no código (e-mail e números; nomes e endereços chegam ao Titan). Agentes: guardrail no próprio agente.
- Permissão `bedrock:ApplyGuardrail` nas roles da Maria (release e produção), por Terraform.
- Acesso, cifra, rede, logs e alarmes: **a levantar** com a equipe de infraestrutura. Já constam: logs de negócio sem dado pessoal e alarmes de custo (memória do projeto, a conferir no Terraform).
- Plano de saída: o modelo troca por variável (`BEDROCK_MODEL_ID`) e já trocou Haiku por Qwen em homologação.

## 3. Teste com dados fictícios
- Feito em 22 e 23/12/2026: guardrail testado com frases inventadas (script e console da AWS); Maria na homologação com a trava ligada (HTTP 200, fluxo correto); `tests/integracao/ia`: 62 de 65 (as 3 falhas são o caso H4 e falham igual antes da anonimização).
- A fazer: provar que nada sai da região (o Sonnet do Visor sai; o Qwen não) e que o fornecedor não retém.
- Já existe: medição de acerto com 66 casos, sem dado real (`docs/ia.md`). Não é prova de isolamento.

## 4. Pareceres
| Instância | Data | Parecer |
|---|---|---|
| EPD |  | pendente |
| CGSI |  | pendente |

## 5. Decisão do CGTI
Pendente.

## 6. Registro
Ligar este ambiente às fichas dos projetos que o usam (Maria, Visor Maria) e reavaliar quando o modelo mudar.
