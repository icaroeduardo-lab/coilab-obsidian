---
tipo: treinamento
status: em andamento
publico: Icaro (estudo, 1 h por dia)
responsavel: Icaro
carga_horaria: 5 h (1 h por dia)
criado_em: "2026-12-03"
tags:
  - treinamento
  - maria
---

# MarIA - guia do sistema pelo código

Guia de estudo das regras de negócio da [[Maria]] (petições com IA), escrito a partir da leitura do código `peticao-ia-main` (cópia local de 02/12/2026, pode não ser a versão em produção) e cruzado com as notas do PDF "Treinamento MarIA". Nenhum dado pessoal.

## Objetivo
Ao final, a pessoa deve ser capaz de:
- explicar o caminho do atendimento, do chatbot ao encerramento;
- dizer o que a IA faz e o que é código ou conferência humana;
- saber o que trava cada etapa e onde o treinamento simplifica a regra.

## Etapas (1 h por dia)
- [ ] Dia 1: Visão geral e pipeline de IA
- [ ] Dia 2: Sumário e conferência
- [ ] Dia 3: Chat (Tykhe) e documentos
- [ ] Dia 4: Personagens, assinatura e gov.br
- [ ] Dia 5: Petição, distribuição, status finais e divergências

---

## 1. Visão geral

- **O que é:** apoio ao autoatendimento da Defensoria. O assistido conversa com um chatbot (WhatsApp/web), manda documentos, e a MarIA organiza tudo num **sumário** estruturado, que vira a **petição inicial** por template.
- **Tipos de ação no código:** Alimentos, Divórcio, Inventário e Credcesta.
- **Órgãos:** NAD (Núcleo de Atendimento Digital) e POMAR (mediação). O caso pode mudar de órgão sem mudar de identidade; só o órgão atual age, o outro só lê.
- **Integrações:** Verde (agendamento, pessoas, caso, distribuição), Tykhe (WhatsApp), gov.br via broker da Defensoria (confirmação de identidade).
- **Stack:** AdonisJS + React (Inertia), PostgreSQL, Redis, filas de jobs.

### Onde a IA entra (só 3 pontos)
1. **Extração de documento:** o LLM lê a imagem da página e devolve os dados no formato do tipo de documento. O tipo **não é adivinhado**: vem da pergunta do chatbot que pediu aquele documento.
2. **Geração do sumário:** duas chamadas. A primeira usa as respostas da entrevista (não a conversa inteira); a segunda completa com os dados dos documentos, sem mudar o que já estava preenchido. O LLM é proibido de fazer contas.
3. **Revisão do texto da petição:** só ortografia, pontuação e concordância. Não pode cortar, resumir nem criar conteúdo.

Todo o resto é código: cálculos (pensão, valor da causa), formatação (CPF, CEP, nomes) e o texto da petição, que sai de um **template fixo**. O sistema guarda o original da IA ao lado da versão corrigida pela equipe, para medir a qualidade.

---

## 2. Regras de negócio por etapa

### Etapas (status) do atendimento

| Etapa | Rótulo | O que acontece |
| --- | --- | --- |
| `INTERVIEW` | Entrevista | Assistido ainda no chatbot |
| `ANALYSIS_QUEUE` | Fila | Chatbot terminou; caso sem responsável |
| `RETURNED_FROM_ORGANIZATION` | Devolvido | Caso que voltou do POMAR, aguardando o órgão de origem |
| `ANALYSIS` | Em Análise | Trabalho ativo: sumário, documentos, personagens, caso no Verde |
| `WAITING` | Aguardando resposta | Esperando o assistido; volta sempre para Em Análise |
| `PETITION_READY` | Pronto para Petição | Confirmar o sumário e gerar a petição |
| `PETITION_GENERATED` | Petição Gerada | Revisar a petição, preparar e enviar a distribuição |
| `PETITION_DISTRIBUTED` | Petição Distribuída | Peça no Verde; falta comunicar o assistido |
| `CLOSING_NOTICE` | Comunicação de Encerramento | Defensor avisa o assistido pelo chat |
| `FINISHED` | Finalizado | Só leitura; chat bloqueado (no POMAR, selo "Acordo") |
| `NOT_SERVED` | Encerrado sem atendimento | Motivo do catálogo ou "Outros" com justificativa |
| `CANCELLED` | Cancelado | Chatbot encerrado antes da fila; não reabre |

Regras gerais:
- Quem assume o caso (ou o devolve para Em Análise) vira o responsável.
- Transferir ao POMAR zera o responsável e põe o caso na fila do POMAR. Casos de alimentos com pedido de acordo e **sem violência do réu** já vão sozinhos ao POMAR no fim do chatbot.
- Reabrir (gerente ou defensor): Finalizado volta para Comunicação de Encerramento (se distribuído) ou Petição Gerada (sem distribuição); Encerrado sem atendimento volta para Em Análise.

### Sumário e conferência
- O sumário é dividido em **seções** (ex.: alimentos: petição, autor, representante legal, despesas, requerido, defensor, testemunhas).
- Cada seção pode ser marcada como **conferida**. O sistema grava uma "impressão digital" (hash) do conteúdo: se o dado muda depois, a seção volta sozinha para **não conferida**, sem aviso.
- Ao gerar o sumário de novo, as seções que não mudaram **continuam conferidas**.
- **Conferir não é obrigatório** para avançar. É orientação. O que confirma é o botão **Confirmar Sumário** (com a caixa "Revisei os dados do sumário"), e ele só existe em Pronto para Petição.
- Valores da pensão (alimentos, NAD): percentual pelo nº de autores (1: 30%, 2: 40%, 3: 45%, 4+: 50%) + 10% por autor com problema de saúde; renda com piso de 1 salário mínimo ou estimada por bens (2 a 5 SM); valor da causa = 12 × valor mensal. **Editar a renda não recalcula**: use a calculadora ao lado de "Valor da Causa" e salve o sumário.
- Se o campo Vara estiver vazio em alimentos, o código preenche "Vara de Família".

### Chat do atendimento (WhatsApp via Tykhe)
- Só funciona nas etapas de trabalho humano (fila até comunicação de encerramento). Bloqueado na entrevista, em encerrados e cancelados.
- O pedido de conversa fica pendente por 24 h; sem resposta, expira.
- A **janela de 24 h conta a partir da última resposta do assistido**, não do envio do pedido. Fora dela, só "Reiniciar conversa".
- Anexos pelo chat: JPG, PNG ou PDF até 10 MB.

### Documentos
- **Document** = arquivo bruto. **Attachment** = documento identificado (tipo + dados extraídos). O analista pode corrigir os dados; o original da IA fica guardado.
- Se o assistido manda um documento diferente do pedido, ele fica com o tipo pedido; a correção é do analista.
- Arquivo inútil pode ser marcado "não útil" (nunca é apagado) e começa em "Removidos" na exportação.
- Upload manual em Arquivos: limite de 5 MB. A partir de Petição Distribuída, arquivo só entra pelo chat.

### Personagens, assinatura e identidade
- Personagens vêm do sumário (autor, réu, interessado), identificados pelo CPF. **O sumário é a fonte da verdade**; o Verde é destino.
- Confirmar um personagem cadastra (ou reaproveita) a pessoa no Verde. Basta **um** confirmado para atualizar o caso; quem ficou sem CPF é incluído à mão no Verde. Há também "Já atualizei direto no Verde".
- **Quem assina a declaração de hipossuficiência:** o representante legal sempre; cada autor com 16 anos ou mais (exige data de nascimento no sumário); no POMAR, o requerido, porque lá ele é parte autora do acordo.
- **Prova:** foto segurando o documento **ou** confirmação gov.br (bronze, prata ou ouro). Havendo várias fotos do mesmo CPF, vale a mais recente. Foto só conta se tiver dono (CPF) indicado.
- **Link gov.br:** expira em cerca de 15 minutos (padrão do código). Expirado, gere outro. A declaração traz uma chave e um QR que qualquer pessoa pode conferir numa página pública, que mostra só o CPF mascarado, a data e o nível.

### Geração da petição
- **Pronto para Petição exige o caso atualizado no Verde.** Sumário conferido e arquivos avaliados são só orientação na janela.
- Ao marcar pronto, os defensores do órgão são avisados. Se a petição já tinha sido gerada antes, o caso vai direto para Petição Gerada.
- Confirmar Sumário dispara a geração (template + revisão da IA). Ao terminar, o caso passa **sozinho** para Petição Gerada. A data da petição é a do dia da geração.
- Não há volta de Petição Gerada para Pronto para Petição. Corrija direto o sumário e a petição. Regerar é só do admin.
- Retornar para Análise (de Pronto ou Gerada) exige justificativa e mantém a petição como está.

### Distribuição e status finais
- Em Petição Gerada: preparar e enviar a distribuição ao Verde. Quando o Verde confirma, o caso vai **sozinho** para Petição Distribuída (o envio não encerra o atendimento).
- **Indicar distribuição:** se a peça foi distribuída fora da MarIA, o caso pula direto para Comunicação de Encerramento.
- A partir de Petição Distribuída, sumário e petição ficam bloqueados.
- Comunicação de Encerramento → **Finalizar** fecha as sessões e bloqueia o chat.
- **POMAR:** "Encerrar com acordo" finaliza direto de Petição Gerada.

---

## 3. Divergências entre o treinamento e o código

| Tema | Treinamento | Código |
| --- | --- | --- |
| Quem confirma o sumário | "A Defensora" devolve ou confirma | Qualquer pessoa do órgão com permissão de analisar, inclusive o papel **Analista** |
| Conferência | Lista o roteiro para gerar | Só o caso atualizado no Verde é obrigatório; conferir seções e avaliar arquivos é orientação |
| Vara | Campo em branco a preencher | Em alimentos, vazio vira "Vara de Família" automaticamente (Comarca e Fórum continuam à mão) |
| Fluxo final | Pronto → Gerada → Distribuída → Comunicação → Finalizado | Há atalhos: "Indicar distribuição" pula Distribuída; no POMAR o acordo finaliza direto da Gerada |
| Janela de 24 h | "Janela expirada" | Conta da última resposta do assistido, não do pedido |
| Anexos | Até 10 MB | 10 MB pelo chat; 5 MB no upload manual de arquivos e na foto de assinatura |
| Requerido no POMAR | Assina | Assina como parte autora do acordo e também precisa de data de nascimento para a regra dos 16 anos |
| gov.br | "Se expirar, Gerar outro" | O link vale cerca de 15 minutos |

Divergência interna do próprio repositório: o documento `docs/domain/atendimento/workflow-atendimento.md` diz que o caso devolvido pelo POMAR vai para Em Análise ou para a fila. O código atual leva para a etapa **Devolvido** (`RETURNED_FROM_ORGANIZATION`), e o documento nem lista essa etapa. O código é a fonte mais confiável.

## 4. Pontos de atenção
- Editar a renda ou o percentual não recalcula a pensão: sempre usar a calculadora.
- Sem data de nascimento no sumário, o sistema não pede assinatura de autor de 16+ e a declaração pode sair incompleta.
- Documento trocado pelo assistido fica com o tipo errado até alguém corrigir.
- Vídeo, áudio e PDF com senha não passam pela extração.
- Mudar o caso de órgão apaga o vínculo do caso no Verde e os personagens confirmados; é preciso refazer.
- O tipo de documento e o sumário de cada atendimento usam o formato (schema) da época em que foram gerados; mudanças no modelo só valem para atendimentos novos.

## 5. O que não ficou claro
- Se a cópia local é a mesma versão de produção (não há histórico git na pasta).
- Se existe regra de negócio que restringe a confirmação do sumário a defensores fora do sistema (orientação de trabalho), já que o código não restringe.
- Como o Tykhe mostra ao assistido o pedido de autorização (o texto do template fica do lado do Tykhe).
- Regras de Divórcio, Inventário e Credcesta: o treinamento só cobre alimentos.

## Materiais
- Notas do PDF "Treinamento MarIA" (02/12/2026), na biblioteca do projeto.
- No código: `docs/domain/atendimento/`, `docs/core/backend/pipeline-ia.md` e a ajuda da própria tela em `apps/web/app/prelegal/help/`.

## Como avaliamos
Explicar em voz alta o caminho de um caso de alimentos, do chatbot ao Finalizado, dizendo o que trava cada passo.

## Quem já concluiu
- 
