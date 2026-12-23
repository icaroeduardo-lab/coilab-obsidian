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

## Fase 0 - Alinhamentos antes de qualquer projeto
> Decisões institucionais feitas uma vez (não por projeto). Sem elas, cada projeto reinventa o rito. Estado e dono de cada item: [[Alinhamentos de governança de IA (fase 0)]]. Se um item estiver aberto, o projeto cita qual regra provisória usou.

| # | Alinhamento | Artigo | Pergunta a fechar |
|---|---|---|---|
| 0.1 | Quem classifica o risco e como | art. 5º, § 1º | Roteiro de perguntas e registro do nível |
| 0.2 | Modelo de AIA | art. 6º, III | Modelo único e quando é exigido |
| 0.3 | Rito de homologação no CGTI | arts. 11 e 19 (rito e prazo: sem artigo, prática do COILAB) | Entrada, prazo, pauta e ata |
| 0.4 | Ambientes de IA institucionais aprovados | arts. 2º, III, e 8º | Lista oficial, com [[Modelo - Homologação de ambiente de IA]] |
| 0.5 | Regra de dados: o que pode ir a qual IA | art. 8º | Tabela dado x ambiente |
| 0.6 | Aviso de IA e canal de contestação | arts. 6º, I, e 17 | Texto padrão e onde fica no site |
| 0.7 | Cláusulas padrão de contrato | art. 18 | Minuta única (LGPD, auditoria, portabilidade) |
| 0.8 | Inventário e reavaliação periódica | arts. 5º, § 2º, e 12, II (periodicidade: sem artigo, prática do COILAB) | Quem mantém e de quanto em quanto tempo |
| 0.9 | Fluxo de incidente ao EPD | art. 10 | Contato, prazo e responsável |
| 0.10 | Capacitação em 60 dias | art. 16 | Quem controla a conclusão |

## Etapas e portões

| # | Etapa | Artigo | Entradas | Saídas | Responsável | Portão (só segue se...) |
|---|---|---|---|---|---|---|
| 1 | Concepção e classificação de risco | art. 5º (e 7º) | Demanda; descrição do uso da IA e dos dados | Nível I a IV registrado e justificado; ficha no inventário | Unidade requisitante e COILAB (art. 5º, § 1º) | Nível definido. **Nível IV: para aqui** (art. 7º) |
| 2 | Avaliação de impacto (AIA) | arts. 2º, VII, e 6º, III | Nível; fluxo de dados; público afetado | AIA documentada; riscos e medidas | COILAB com a unidade (sugestão) | Nível III: AIA pronta antes de qualquer desenvolvimento (art. 6º, III). Nível I/II: dispensada, registrar |
| 3 | Privacidade: EPD e LGPD | art. 13 (e 3º, V) | Fluxo de dados; AIA | Parecer ou orientação da EPD; base legal; retenção; minimização | EPD é consultada (art. 13) | EPD ouvida no planejamento quando houver dado pessoal |
| 4 | Segurança e homologação prévia | arts. 6º, III, e 11 | AIA; arquitetura; ambiente de IA | Análise do CGSI (risco médio/alto com impacto em segurança); aprovação do CGTI | CGSI e CGTI (arts. 6º, III, e 11) | Nível III: homologação do CGTI antes de produção |
| 5 | Desenvolvimento | arts. 8º, 14 e 15 | Requisitos; decisões das etapas 1 a 4 | Sistema com IA trocável, prompts versionados no repositório, supervisão humana e aviso de IA; manual do fluxo | Equipe do projeto e COILAB (suporte, art. 12, I) | Lógica do processo documentada por servidor (art. 15, IV); dados protegidos só em IA institucional (art. 8º) |
| 6 | Testes, acurácia e viés | art. 6º, II e III (e 12, I) | Conjunto de teste; casos reais anonimizados | Relatório de acurácia, robustez e viés | COILAB (art. 12, I) | Nível III: testes formais de viés aprovados (art. 6º, III). Nível II: validação de segurança e supervisão documentada |
| 7 | Homologação e implantação | arts. 11, 12 e 16 (aviso: 6º, I; contestação: 17) | Relatório de testes; AIA; parecer da EPD | Decisão registrada; treinamento de usuários; aviso de IA e canal de contestação no ar; ficha do inventário atualizada | CGTI (art. 11); COILAB (inventário, art. 12, II) | Decisão registrada; usuários novos treinados em até 60 dias (art. 16) |
| 8 | Operação e monitoramento | art. 10 (monitoramento: sem artigo, prática do COILAB) | Sistema em produção | Logs sem dado pessoal; indicadores; incidentes reportados | Unidade requisitante e equipe | Incidente vai ao EPD de imediato (art. 10) |
| 9 | Reavaliação | art. 5º, §§ 1º e 2º | Mudança de modelo, de uso ou de risco; prazo periódico | Classificação e AIA revistas | COILAB e unidade (art. 5º, §§ 1º e 2º) | Refazer etapas 2 a 7 se o risco mudou |
| 10 | Descontinuação | arts. 13 e 18, III (descontinuar: sem artigo expresso, prática do COILAB) | Decisão de encerrar | Dados, prompts e logs entregues em formato aberto; ficha com `status: descontinuado` e motivo | Unidade e COILAB; EPD consultada (art. 13) | Portabilidade cumprida (art. 18, III); nunca apagar a nota |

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
