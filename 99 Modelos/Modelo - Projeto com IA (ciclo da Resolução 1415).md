---
tipo: projeto
etapa: demanda
status: ativo
dimensao: projetos
unidade_demandante: 
responsavel: 
parceiros: 
envolve_ia: sim
sistema_ia: "[[]]"
nivel_risco: 
inicio: "{{date}}"
prazo: 
tags:
  - projeto
  - ia
---

# {{title}}

> Ciclo de vida de projeto com IA conforme a [[Resolução DPRJ - Política de IA]] (1415). Use no lugar do [[Modelo - Projeto]] quando houver IA, e cadastre a ficha em `06 Inventário de IA` (modelo [[Modelo - Sistema de IA]]). Marque cada portão só com evidência (link ou arquivo). Checklist por exigência: [[Checklist - Resolução 1415 por projeto]].
> **Responsáveis:** o que está no texto da resolução vem com o artigo; o restante é sugestão do COILAB.

## Demanda
- Problema real e quem sofre com ele:
- Quem trouxe:
- Cabe ao laboratório? Por quê:

## Etapas e portões

| # | Etapa | Entradas | Saídas | Responsável | Portão (só segue se...) |
|---|---|---|---|---|---|
| 1 | Concepção e classificação de risco | Demanda; descrição do uso da IA e dos dados | Nível I a IV registrado e justificado; ficha no inventário | Unidade requisitante e COILAB (art. 5º, § 1º) | Nível definido. **Nível IV: para aqui** (art. 7º) |
| 2 | Avaliação de impacto (AIA) | Nível; fluxo de dados; público afetado | AIA documentada; riscos e medidas | COILAB com a unidade (sugestão) | Nível III: AIA pronta antes de qualquer desenvolvimento (art. 6º, III). Nível I/II: dispensada, registrar |
| 3 | Privacidade: EPD e LGPD | Fluxo de dados; AIA | Parecer ou orientação da EPD; base legal; retenção; minimização | EPD é consultada (art. 13) | EPD ouvida no planejamento quando houver dado pessoal |
| 4 | Segurança e homologação prévia | AIA; arquitetura; ambiente de IA | Análise do CGSI (risco médio/alto com impacto em segurança); aprovação do CGTI | CGSI e CGTI (arts. 6º, III, e 11) | Nível III: homologação do CGTI antes de produção |
| 5 | Desenvolvimento | Requisitos; decisões das etapas 1 a 4 | Sistema com IA trocável, prompts versionados no repositório, supervisão humana e aviso de IA; manual do fluxo | Equipe do projeto e COILAB (suporte, art. 12, I) | Lógica do processo documentada por servidor (art. 15, IV); dados protegidos só em IA institucional (art. 8º) |
| 6 | Testes, acurácia e viés | Conjunto de teste; casos reais anonimizados | Relatório de acurácia, robustez e viés | COILAB (art. 12, I) | Nível III: testes formais de viés aprovados (art. 6º, III). Nível II: validação de segurança e supervisão documentada |
| 7 | Homologação e implantação | Relatório de testes; AIA; parecer da EPD | Decisão registrada; treinamento de usuários; aviso de IA e canal de contestação no ar; ficha do inventário atualizada | CGTI (art. 11); COILAB (inventário, art. 12, II) | Decisão registrada; usuários novos treinados em até 60 dias (art. 16) |
| 8 | Operação e monitoramento | Sistema em produção | Logs sem dado pessoal; indicadores; incidentes reportados | Unidade requisitante e equipe | Incidente vai ao EPD de imediato (art. 10) |
| 9 | Reavaliação | Mudança de modelo, de uso ou de risco; prazo periódico | Classificação e AIA revistas | COILAB e unidade (art. 5º, §§ 1º e 2º) | Refazer etapas 2 a 7 se o risco mudou |
| 10 | Descontinuação | Decisão de encerrar | Dados, prompts e logs entregues em formato aberto; ficha com `status: descontinuado` e motivo | Unidade e COILAB; EPD consultada (art. 13) | Portabilidade cumprida (art. 18, III); nunca apagar a nota |

## O que muda por nível de risco

| Etapa | I - Baixo | II - Médio | III - Alto |
|---|---|---|---|
| Documentação | Simplificada | Completa | Completa |
| Aviso de uso de IA | Obrigatório | Obrigatório | Obrigatório |
| AIA | Não | Não (registrar a dispensa) | **Sim, antes** |
| Testes de viés | Não | Recomendado | **Obrigatórios** |
| Supervisão humana documentada | Boa prática | **Obrigatória** | **Obrigatória** |
| Validação de segurança / CGSI | Não | Sim; CGSI se houver impacto relevante | Sim, com CGSI |
| Homologação no CGTI | Não | Registrar ciência (sugestão) | **Obrigatória** |
| Auditoria técnica periódica | Não | Não | **Sim** (periodicidade do CGSI) |
| EPD | Se houver dado pessoal | Se houver dado pessoal | Sempre que houver dado pessoal |
| Nível IV | **Proibido** em qualquer etapa (art. 7º) | | |

## Registro dos portões
| # | Etapa | Data | Evidência | Quem aprovou |
|---|---|---|---|---|
| 1 | Classificação | | | |
| 2 | AIA | | | |
| 3 | EPD | | | |
| 4 | CGSI e CGTI | | | |
| 5 | Desenvolvimento | | | |
| 6 | Testes e viés | | | |
| 7 | Homologação e implantação | | | |
| 8 | Operação | | | |
| 9 | Reavaliação | | | |
| 10 | Descontinuação | | | |

## Hipótese e indicadores
- O que vamos testar:
- Critério de sucesso:
- Critério de saída (quando paramos):

## Decisão
- Data e instância:
- Decisão: seguir, ajustar ou encerrar
- Justificativa:

## Aprendizados
Registrar mesmo se o projeto for encerrado.

## Relacionado
- [[Checklist - Resolução 1415 por projeto]]
- [[Resolução DPRJ - Política de IA]]
