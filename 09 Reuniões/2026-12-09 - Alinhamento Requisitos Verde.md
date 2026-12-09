---
tipo: reuniao
data: 2026-12-09
hora: "10:28"
convidados:
  - Diogo Leite Mesquita
  - Anderson Marinovic
  - Yann Naylor Francisco
  - Thaiana Lima
  - Gustavo Pinto
  - Camila Maura Moreira da Silva
  - Jhony de Paula Botelho
  - Icaro Luiz Albar Eduardo
falaram:
  - Camila Maura Moreira da Silva
  - Thaiana Lima
  - Anderson Marinovic
  - Diogo Leite Mesquita
  - Jhony de Paula Botelho
projeto: Verde
fonte: "Anotações do Gemini (Google Drive, 09/12)"
gravacao: 
tags:
  - reuniao
  - verde
---

# Alinhamento Requisitos Verde

> Ata gerada automaticamente pelo Gemini; pode conter erros. Transcrição: [[2026-12-09 - Alinhamento Requisitos Verde (transcrição)]].

## Resumo

Alertas do prontuário na pauta do dia (modal com verificação em três níveis, liberação isolada), remoção automática de órgãos inativados por desmembramento dos mapeamentos TJ x Defensoria, configuração manual de destinatários de intimação (PJe e EPROC, fora o DCP) com justificativa obrigatória na reatribuição, ocultar vigência e público-alvo na lista de avisos para usuários comuns, lixeira de mensagens com exclusão lógica e retenção de 30 dias, rascunho da nova pauta do dia (filtros na barra lateral, ações no menu de três pontos, número do processo clicável, layout responsivo só depois da caixa em janeiro), presença e falta gerando andamento no caso e erro de protocolização no EPROC por divergência nos tipos de petição e anexo.

## Decisões

### Precisa de mais conversa

- **Ajustes na migração de processos.** A necessidade de ajustes na migração de processos e casos com MNI ficou pendente de confirmação com a equipe responsável.

### Alinhada

- **Alertas na pauta do dia.** Exibidos em modal, com verificação em três níveis (pessoa, órgão e usuário/agendamento), no prontuário, na pauta e na lista de agendamentos da CRC; podem subir de forma isolada, antes da pauta responsiva.
- **Órgãos inativados.** São removidos dos mapeamentos e da carga diária quando não estiverem em desmembramento; o direcionamento de intimação é removido automaticamente se o órgão for inativado.
- **Justificativa de reatribuição.** Obrigatória (texto livre) apenas ao transferir a representação de um assistido de outro órgão.
- **Destinatários de intimação.** Administradores de órgão e operadores de comunicação configuram a partir de um caso; vale para PJe e EPROC, não para o DCP; na migração entre MNI a configuração é copiada.
- **Avisos.** Colunas de vigência e público-alvo ocultas para usuários comuns; reorganização do menu de ferramentas junto com o novo cabeçalho.
- **Lixeira de mensagens.** Exclusão lógica, retenção de 30 dias, mostrando quem excluiu.
- **Pauta do dia.** Nome do assistido vira link para o prontuário; número do processo visível e clicável (abre a consulta); ações em menu de três pontos; presença ou falta gera andamento no caso.

## Próximas etapas
Crie uma nota por tarefa em `11 Tarefas` (Modelo - Tarefa) com `origem` apontando para esta reunião.

### Thaiana Lima

- [ ] Validar as issues dos alertas do prontuário (modal na pauta do dia, no prontuário e na lista da CRC), com prioridade de deploy antes da pauta responsiva.
- [ ] Consultar Rafael se o sistema já registra a regra aplicada na distribuição automática de intimações, para exibi-la na caixa.
- [ ] Conversar com Taita sobre a migração de processos entre PJe e EPROC (vínculo do caso e cópia da configuração de destinatário).
- [ ] Incluir a opção de gerenciamento de avisos no menu de ferramentas do Verde.
- [ ] Verificar com Talita o escopo da auditoria (registro de exclusão de mensagens entre órgãos).
- [ ] Consultar Gustavo sobre a reunião de sexta-feira, sobre os logs do Verde (convite à equipe técnica e participação do Rafael).
- [ ] Apresentar os protótipos da caixa de intimações e da pauta do dia na próxima reunião (o Gemini registrou "quarta-feira, dia 22"), incluindo o fluxo de alteração de caso.
- [ ] Refinar o protótipo da pauta com Wander (link no nome do assistido, número do processo clicável, demais dados no modal).
- [ ] Verificar se já existe a opção de notificar o assistido no agendamento interno (agenda e tela do caso).
- [ ] Apresentar novas evoluções do protótipo da pauta conforme o desenvolvimento previsto para janeiro.
- [ ] Levar a Felipe e Rafael o problema do tipo de arquivo da petição (erro de protocolização no EPROC) e criar issue para liberar a edição do tipo de arquivo.
- [ ] Incluir nas especificações da nova pauta o andamento automático de presença e falta.

### Camila Maura Moreira da Silva

- [ ] Contatar Talita sobre as issues pendentes de pré-atendimento e pré-atendimento de vara.

### Sem responsável (não atribuído)

- [ ] Ajustar o desmembramento e a carga diária para não incluir órgãos inativados nos mapeamentos TJ x Defensoria, removê-los se já mapeados e tratar o passivo.
- [ ] Verificar como as intimações de processos sigilosos chegam via MNI (se as partes são identificadas quando a Defensoria já está habilitada).
- [ ] Implementar a lixeira de mensagens entre órgãos (exclusão lógica, 30 dias, autor da exclusão).

Tarefas do Icaro nesta reunião, se houver: nenhuma atribuída a ele pelo Gemini.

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

## Relacionado
- [[2026-12-09 - Alinhamento Requisitos Verde (transcrição)]]
- [[2026-12-02 - Alinhamento Requisitos Verde]]
- [[2026-11-25 - Alinhamento Requisitos Verde]]
