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
- Retenção: a classificação de sentimento usa o projeto Bedrock `sentimento-zdr`, de retenção zero (README, #712). Retenção dos demais usos: **a confirmar**.
- Treino pelo fornecedor: **a confirmar** nos termos do serviço.
- Contrato e cláusulas: **a confirmar**.

## 2. Controles
- Acesso, cifra, rede, logs e alarmes: **a levantar** com a equipe de infraestrutura. Já constam: logs de negócio sem dado pessoal e alarmes de custo (memória do projeto, a conferir no Terraform).
- Plano de saída: o modelo troca por variável (`BEDROCK_MODEL_ID`) e já trocou Haiku por Qwen em homologação.

## 3. Teste com dados fictícios
- A fazer: rodar casos fictícios e provar que nada sai da região e que o fornecedor não retém.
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
