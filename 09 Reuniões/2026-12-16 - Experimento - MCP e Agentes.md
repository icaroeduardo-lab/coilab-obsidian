---
tipo: reuniao
data: 2026-12-16
hora: "15:00"
convidados:
  - Filipe Braida do Carmo
  - CAMILA MAURA MOREIRA DA SILVA
  - Diogo Leite Mesquita
  - ICARO LUIZ ALBAR EDUARDO
  - IRAN TEIXEIRA DE OLIVEIRA
  - NICOLE PEREIRA PESSOA
falaram:
  - Filipe Braida do Carmo
  - CAMILA MAURA MOREIRA DA SILVA
  - Diogo Leite Mesquita
  - ICARO LUIZ ALBAR EDUARDO
  - IRAN TEIXEIRA DE OLIVEIRA
projeto: "[[Maria - atendimento automatizado]]"
fonte: Google Meet, anotações do Gemini (revisar)
gravacao: https://drive.google.com/file/d/1Hfwx9hqIGa_wkSNDf9eO_dBjfCMcPRUv/view
tags:
  - reuniao
  - maria
  - mcp
  - agentes
---

# Experimento - MCP e Agentes (16/12)

> Anotações geradas pelo Gemini no Google Meet; podem conter erros (nomes de sistemas e de pessoas saem trocados em alguns pontos: "CERPRO" é o SERPRO, "Dra. Sian" é a Dra. Suian). Duração: 1h45. Transcrição: [[2026-12-16 - Experimento - MCP e Agentes (transcrição)]].

## Resumo

Validação de documentos por QR code ficou fora da versão zero, o sigilo dos documentos foi mapeado e o modo agêntico da Maria seguirá com roteiros fechados.

**Validação de documentos de identidade (QR code).** Validar CNH, RG e CIN pelo QR exige chaves públicas do SERPRO e talvez contrato, com prazo estimado de ao menos 7 meses. Grande parte do público não tem CNH ou usa identidade antiga sem QR. Despriorizada na versão zero; a discussão vai para 2027.

**Sigilo e temporalidade de dados (Verde e Maria).** Os documentos do pré-atendimento (comprovantes de residência e renda) entram no Verde sem marcação de sigilo e ficam visíveis a quem acessa o prontuário. A diretriz é aplicar os níveis de sigilo 1 e 2. A Maria já restringe a visualização por órgão, o Verde não. A política de expiração dos dados está sendo desenhada com a equipe da Kodoc.

**Agentes e MCP na Maria.** O Filipe demonstrou a integração por MCP, que conecta agentes externos à Maria Atendimento (editar sumário, consultar arquivos, registrar anotações). Camila e Diogo alertaram para o risco de dar comandos livres ao usuário (conformidade, erro operacional, falta de guardrails). Consenso: modo agêntico com roteiros predefinidos e verificação automática de pendências antes da análise humana. Hoje quatro residentes jurídicos fazem a triagem manual. Ideia de chave de API individual do Gemini por usuário (Ícaro) esbarra em limite de tokens e na privacidade de dados pessoais.

**Custos.** Para estimar o custo com modelos tipo Gemini Flash, é preciso definir o nível das tarefas, testar com atendimentos simulados e multiplicar as chamadas por atendimento pelo volume.

**Uso da Maria no NAD.** O sistema já mede ações e cliques, com variação grande entre analistas; Camila pediu cautela por causa da diversidade de fluxos. Registro de 224 usos do envio enfileirado de mensagens. Monitorar tempo de tela (ideia do Ícaro) foi descartado por ser impreciso. Hipótese do Diogo: a frequência de edição do sumário pode se relacionar com a qualidade das petições.

**Como mapear o trabalho do NAD.** Etnografia, questionário e conversa foram comparados. Começar com conversas informais em pequenos grupos (Mariana, Cris, Fábio, Gabriela), sem gerar constrangimento. Cuidado com divulgação interna de projetos para evitar ruído com a diretoria.

**Ferramenta VIA.** Camila demonstrou upload de documentos, prompts personalizáveis, atalhos de skills (@ e #), modos chat e geração de peças, limite de 3 milhões de tokens por interação, análise adversarial e assessores especializados. Filipe vê o maior valor em assessores digitais integrados ao Verde, esbarrando na governança de dados sensíveis.

**Outros.** Comitê da Bahia lento, entregas para o próximo ano. Filipe escreve um artigo de revisão sistemática sobre agentes LLM em tarefas sequenciais.

## Decisões

**Alinhadas:**

- **Sem QR code na versão inicial.** A validação por QR de documentos fica fora da V0.
- **Níveis de sigilo nos documentos.** Aplicar sigilo aos comprovantes de renda e residência nos sistemas integrados (Verde e Integra).
- **Escopo controlado para IA.** Prompts fechados e robôs para conferir o sumário, sem prompt aberto ao usuário.
- **Sem monitoramento de tempo de tela.** Prioridade ao mapeamento humano dos processos.
- **Mapear os fluxos do NAD com autorização.** Conversar antes com a Dra. Suian.

## Próximas etapas
As tarefas desta reunião ficam em `11 Tarefas`; a lista abaixo vem das anotações do Gemini, ainda sem nota de tarefa (nenhum prazo foi dito na reunião). A tabela mostra as que já existirem.

- [Filipe] Pesquisar a chave pública do SERPRO e sua disponibilidade para validar documentos por QR code.
- [Filipe] Pedir à Maria uma pesquisa sobre a origem e a disponibilidade pública da chave do SERPRO achada no GitHub.
- [Filipe] Incluir metadados na integração MCP da Maria para o agente conferir sumário e documentos.
- [Filipe] Subir em 16/12 às 23h a correção de status das mensagens do chat: cinza para não entregue ao assistido, vermelho só para erro de envio.
- [Filipe] Disponibilizar em homologação a reabertura do pré-atendimento, para a Camila e a equipe testarem.
- [Ícaro] Entrevistar e observar o trabalho do NAD presencialmente (passar o dia com as colaboradoras), após a resposta da Virgínia e a conversa com a Suian; depois falar com a Ana.
- [sem dono] Demais itens na lista de projetos e ideias abaixo.

```base
filters:
  and:
    - 'tipo == "tarefa"'
    - file.hasLink(this.file)
formulas:
  situacao: 'if(status == "feita", "feita", if(prazo < today(), "atrasada", status))'
views:
  - type: table
    name: Tarefas desta reunião
    order:
      - file.name
      - responsavel
      - prazo
      - formula.situacao
    sort:
      - property: note.prazo
        direction: ASC
```

## Projetos e ideias citados

Prazo: nenhum foi definido na reunião, salvo onde indicado.

### Acordados
| Projeto/ideia | Responsável | Prazo |
|---|---|---|
| Modo agêntico com roteiros fechados e verificação de pendências antes da análise humana | Filipe (desenvolvimento) | sem prazo |
| Níveis de sigilo 1 e 2 nos documentos do Verde e no Integra (marcação na tabela de assuntos, metadados no pré-atendimento) | sem dono | sem prazo |
| Mapeamento dos fluxos do NAD, começando pela conversa com a Dra. Suian | Camila (conversa); Ícaro (entrevistas) | sem prazo |
| Descartar QR code na V0 e monitoramento de tempo de tela | decidido | n/a |

### Em andamento
| Projeto/ideia | Responsável | Prazo |
|---|---|---|
| Integração MCP da Maria (metadados para conferência do sumário) | Filipe | sem prazo |
| Correção de cores do status das mensagens (cinza/vermelho) | Filipe | 16/12, 23h |
| Reabertura do pré-atendimento em homologação | Filipe | sem prazo |
| Política de temporalidade e expiração dos dados com a Kodoc | Camila (com a Kodoc) | sem prazo |
| Pesquisa da chave pública do SERPRO | Filipe | sem prazo |
| Artigo de revisão sistemática sobre agentes LLM em tarefas sequenciais | Filipe | sem prazo |

### Em discussão
| Projeto/ideia | Responsável | Prazo |
|---|---|---|
| Validação por QR code (CNH, RG, CIN, passaporte) com SERPRO, Detran e Proderj | sem dono | 2027 |
| Chave de API individual do Gemini por usuário (limite de tokens e privacidade) | Ícaro (proponente) | sem prazo |
| Estimativa de custo com Gemini Flash por atendimento simulado | Diogo e Filipe | sem prazo |
| Assessores digitais integrados ao Verde (e integração Maria/Verde com a VIA por API ou MCP) | sem dono | sem prazo |
| Relação entre edição do sumário e qualidade das petições | Diogo (hipótese) | sem prazo |
| Cliques e ações como métrica de uso no NAD (com cautela) | Filipe | sem prazo |

### Sem dono
| Projeto/ideia | Responsável | Prazo |
|---|---|---|
| Reunião sobre segregação de acessos na Maria Atendimento (com a Dora Cristina) | Camila indicou; confirmar | sem prazo |
| Política de expiração: prazo de exclusão dos documentos do pré-atendimento e do Verde (com a Kodoc e o Dr. Anderson) | sem dono | sem prazo |
| Entrevistas com amostra de perfis do NAD (Mariana, Cris, Fábio, Gabriela, Ana) | sem dono, apoio do Ícaro | após autorização da Dra. Suian |
| Reuniões individuais com servidores do NAD | sem dono | após autorização da Dra. Suian |
| Roteiro inicial de aplicação do projeto, medição de resultados e custo | sem dono | após o mapeamento |
| Entrega do comitê da Bahia | comitê da Bahia | 2027 |

## Relacionado
- [[Maria - atendimento automatizado]]
- [[Compartilhamento da MarIA com a Bahia]]
