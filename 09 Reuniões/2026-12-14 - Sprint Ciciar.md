---
tipo: reuniao
data: 2026-12-14
hora: "14:58"
convidados:
  - Marcus Vinicius Coutinho Parreiras
  - Miguel Santos de Araujo do Nascimento
  - Elaine Duarte Nunes
  - Lucas de Oliveira Nobrega
  - Diogo Leite Mesquita
  - JULIANA RIBEIRO SANTOS
  - CAMILA MAURA MOREIRA DA SILVA
  - ICARO LUIZ ALBAR EDUARDO
  - Gustavo Pinto
  - Yann Naylor Francisco
  - ANDERSON MARINOVIC
  - Rodrigo Stwart Da Silva Marcal
falaram:
  - Marcus Vinicius Coutinho Parreiras
  - Miguel Santos de Araujo do Nascimento
  - Elaine Duarte Nunes
  - Lucas de Oliveira Nobrega
  - Diogo Leite Mesquita
  - JULIANA RIBEIRO SANTOS
  - CAMILA MAURA MOREIRA DA SILVA
  - ICARO LUIZ ALBAR EDUARDO
projeto: 
fonte: Google Meet, anotações do Gemini (revisar)
gravacao: 
tags:
  - reuniao
  - sprint
  - ciciar
---

# Sprint Ciciar (14/12)

> Anotações geradas pelo Gemini no Google Meet; podem conter erros (nomes de pessoas e de sistemas saem trocados em alguns pontos). Duração: cerca de 42 min. Transcrição: [[2026-12-14 - Sprint Ciciar (transcrição)]]. Organizador: Diogo Leite Mesquita. "Falaram" inclui só quem aparece nas anotações; confira na transcrição.

## Resumo

Pauta do sprint 68: aviso de prisão e classificador, crimes hediondos, projeto de honorários e CCA.

**Classificador de prisão e internação**
Implantado no ambiente de release para testes; o deploy em produção foi remarcado para quarta-feira (16/12). Em produção ele não receberá processos enquanto as rotinas de envio do MMI e as novas rotinas a definir pela Thaiana não ficarem prontas, então o painel de aviso de prisão fica sem dados até lá. A entrega prevista para produção é só um novo endpoint para salvar registros no banco, sem interface no Verde. A Camila reforçou o pedido do Dr. Anderson de ocultar cards zerados nos painéis criminais.

**Crimes hediondos**
A identificação usa os metadados dos processos (capitulações da Lei 8.072, mais tráfico, tortura e terrorismo). Como nem todo processo tem metadados completos nem separa o enquadramento por réu, a equipe começou a extrair os crimes de documentos (guias de recolhimento, comunicações de prisão, boletins de ocorrência). Dúvidas sobre o nível de precisão (artigo específico, réus com crimes mistos) vão por e-mail ao Diogo, que repassa aos especialistas da Defensoria.

**Honorários**
Melhorias no cálculo: identifica a data da citação (juros e correção) e trata sentenças com várias porcentagens. Nos testes contra cálculo manual os resultados ficaram próximos; a diferença vem do fator de correção calculado internamente, porque a API da calculadora do Verde não tem documentação. Nova tabela e endpoint registram o cálculo (processo, datas, explicação em texto, tipo, valores, fatores de correção e juros). Validação: 10 processos recentes, 5 enviados à Juliana para conferência manual. Encontrado erro no download da certidão de trânsito em julgado (baixa documento de outro processo).

**CCA (classificador de intimações)**
Fila acima de 40.000 intimações por excesso de documentos de processos do EPROC (um caso com 931 documentos travou o sistema por mais de dez horas). Filtro novo remove anexos e documentos "outros" e limita a 50 documentos por processo, priorizando decisórios e recentes. A vazão normalizou e a fila zerou. Lucas propôs estender a classificação de honorários ao EPROC (migração em 2027); o Diogo concordou em avaliar.

## Decisões

**Alinhada:**

- **Manter o fluxo normal da sprint** A priorização das rotinas de banco de dados do aviso de prisão será avaliada no fechamento da sprint, em 22/12.

## Próximas etapas
As tarefas desta reunião ficam em `11 Tarefas`; a lista abaixo vem das anotações do Gemini, ainda sem nota de tarefa. A tabela mostra as que já existirem.

- [Miguel Santos de Araujo do Nascimento] Enviar por e-mail ao Diogo as dúvidas sobre crimes hediondos: basta identificar as leis nos metadados ou é preciso discriminar artigos e cada réu para o aviso de prazo?
- [Diogo Leite Mesquita] Repassar essas dúvidas aos especialistas da Defensoria e obter o critério de marcação para o aviso de prazo.
- [Lucas de Oliveira Nobrega] Investigar o erro no download da certidão de trânsito em julgado (baixa documento de outro processo) no cálculo da data inicial dos juros.
- [Lucas de Oliveira Nobrega] Enviar 5 cálculos de honorários feitos pela IA, escolhidos entre os 10 processos mais recentes, à Juliana e ao Diogo.
- [Lucas de Oliveira Nobrega] Verificar a complexidade de classificar processos do EPROC no projeto de honorários.
- [JULIANA RIBEIRO SANTOS] Refazer do zero os 5 cálculos e responder por e-mail com as divergências em relação à IA.
- [Unassigned] Avaliar a priorização das rotinas de envio de processos do aviso de prisão (jobs do MMI) em 22/12, após o fechamento da sprint da equipe de banco de dados e a criação da nova sprint pela Thaiana.
- [Unassigned] Enviar o convite da próxima reunião: quinta-feira, 14/01/2027, às 15h.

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

Para o Icaro gerenciar. Prazos que não foram ditos ficam como "sem prazo".

**Acordados**

| Projeto / ideia | Responsável | Prazo |
|---|---|---|
| Deploy do classificador de prisão e internação em produção (só o endpoint de gravação, sem interface no Verde) | Equipe do Miguel e Elaine | 16/12 (quarta) |
| Validação humana dos cálculos de honorários (5 de 10 processos recentes) | Lucas (envia) e Juliana (valida) | sem prazo |
| Reunião de acompanhamento | Diogo (convite) | 14/01/2027, 15h |

**Em andamento**

| Projeto / ideia | Responsável | Prazo |
|---|---|---|
| Extração de crimes a partir de documentos (guias de recolhimento, comunicações de prisão, boletins) | Miguel e equipe | sem prazo |
| Projeto de honorários: tabela e endpoint de registro do cálculo, fase de homologação e testes de usuário | Lucas | sem prazo |
| Correção do erro de download da certidão de trânsito em julgado | Lucas | sem prazo |
| CCA: filtro de 50 documentos por processo (já aplicado, fila zerada) | Lucas | feito |
| Painel de aviso de prisão (entrega citada pela Elaine para segunda-feira, 21/12; fica sem dados até os jobs) | Elaine | segunda-feira |

**Em discussão**

| Projeto / ideia | Responsável | Prazo |
|---|---|---|
| Nível de precisão para crimes hediondos (artigo, réu, crimes mistos) | Miguel (e-mail) e Diogo (repasse) | sem prazo |
| Ordem de desenvolvimento das rotinas de envio do aviso de prisão (jobs do MMI) | sem dono | 22/12 |
| Ocultar cards zerados nos painéis criminais (pedido do Dr. Anderson, reforçado pela Camila) | sem dono | sem prazo |
| Estender a classificação de honorários ao EPROC (migração em 2027) | Lucas (avaliar) | sem prazo |

**Sem dono**

| Projeto / ideia | Observação |
|---|---|
| Novas rotinas de envio de processos a definir pela Thaiana | Sem responsável nem data; bloqueiam dados em produção |
| Convite da próxima reunião | Anotado como "Unassigned"; o Diogo aprovou a data |

## Detalhes

Ver o resumo acima e a [[2026-12-14 - Sprint Ciciar (transcrição)|transcrição]] para a sequência completa. Marcações de tempo úteis: pauta (00:02), classificador (00:03), crimes hediondos (00:05), cronograma dos jobs (00:11), cards zerados (00:16), honorários (00:19), validação com a Sejur (00:27), CCA (00:33), próximos passos (00:39).

## Relacionado
- [[2026-12-14 - Sprint Ciciar (transcrição)]]
