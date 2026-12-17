---
tipo: reuniao
data: 2026-12-17
hora: "10:30"
convidados:
  - Filipe Braida do Carmo
  - Thaiana Lima
  - Talita Ribeiro
  - Camila Maura Moreira da Silva
  - Diogo Leite Mesquita
  - Felipe Martins Costa Brito
  - Icaro Luiz Albar Eduardo
  - Iran Teixeira de Oliveira
  - Nicole Pereira Pessoa
falaram:
  - Filipe Braida do Carmo
  - Camila Maura Moreira da Silva
  - Felipe Martins Costa Brito
  - Talita Ribeiro
  - Thaiana Lima
  - Diogo Leite Mesquita
  - Icaro Luiz Albar Eduardo
projeto: ID Verde
fonte: "Transcrição do Google Meet (gravação de 17/12, 10h08)"
gravacao: "https://drive.google.com/file/d/1Bru_gH-83oSHmS668DDEUMWcYgTrgOCU/view"
tags:
  - reuniao
  - verde
  - id-verde
---

# Reunião ID Verde (DPRJ, CRC e COPPE)

> Ata feita a partir da transcrição automática do Google Meet; pode conter erros. Transcrição: [[2026-12-17 - Reunião ID Verde (DPRJ, CRC e COPPE) (transcrição)]]. Pauta do convite: apresentar o projeto e o produto ID Verde, colher dúvidas, validações e sugestões, e pactuar os próximos passos. Duração: 01:36 de gravação.

## Resumo

O Braida (COPPE) apresentou o ID Verde: uma ferramenta de verificação de identidade por biometria, e não um sistema que decide. A pessoa recebe um link com prazo, envia um documento com CPF e faz a prova de vida (liveness) por vídeo. Um pipeline automático gera métricas, e a decisão (confirmar, dúvida ou negar) vai, na primeira fase, sempre para a mesa da CRC. O aplicativo que pediu a verificação (Maria, App Cidadão) decide o que fazer com o resultado.

Mostrou o sistema funcionando. Há três perfis (administrador, gerente, analista) e um caso por vez para o analista. O analista vê o caso por 24 horas e o gerente por 7 dias. Os dados sensíveis (CPF e imagem) são apagados em 30 dias, mas o resultado dos modelos fica. Tudo é auditável, inclusive tentativas de acesso negadas. Esses valores são só padrões iniciais e podem mudar.

O Felipe Brito (CRC) achou o desenho próximo do que a CRC precisa e propôs substituir o modelo atual de validação, mantendo o GovBR (que faz cerca de 60% das validações hoje). A Talita e a Thaiana discutiram como encaixar isso no aplicativo (reaproveitar ou separar a "solicitação de validação"). O Icaro defendeu usar o rosto do cadastro do Verde na comparação. O Braida respondeu que o ID Verde é independente e que dados do Verde só entrariam depois, para dar mais confiança. Também apareceu a ideia de uma "taxa de confiança do canal" que decai com o tempo. No fim, combinaram uma fase de pré-teste interna e nova reunião em 13/01/2027.

Fora da pauta, no início: o Felipe Brito vira o Verde para o recesso amanhã (18/12) às 16h. Isso bloqueia agendamento, encaminhamento, envio de mensagem e consulta de caso. O fluxo do NAD fica excepcionalizado e o agendamento pelo WhatsApp e pelo aplicativo não muda.

## Decisões

- O ID Verde é só um mecanismo de biometria. As regras de confiança, de quando pedir validação e de o que fazer com o resultado ficam com cada aplicativo (Braida, Felipe Brito, Talita).
- A CRC vai substituir o modelo atual de validação pelo ID Verde, mantendo o GovBR. O órgão não terá uma estrutura própria de validação no ID Verde, para não criar duas mesas (Felipe Brito e Talita).
- Na primeira fase tudo vai para a mesa da CRC, sem decisão automática. Nos testes, dúvida vai para dois analistas. Em produção, a validação dupla provavelmente não cabe na equipe (Braida e Felipe Brito).
- Antes do público, haverá um pré-teste interno, em ambiente controlado, com voluntários da Defensoria (cerca de 216 pessoas, segundo o Felipe Brito). Não será com assistidos, até porque envolve documentos pessoais (Felipe Brito, Icaro, Braida).
- No aplicativo não se mexe agora. Os testes iniciais da CRC usam os pedidos de validação do aplicativo, e o levantamento de onde validar vale para o fluxo do WhatsApp (Felipe Brito).
- Nova reunião em 13/01/2027, quarta-feira, às 15h (convite da Camila, 15h às 17h), com o levantamento do WhatsApp, o desenho do teste e o cronograma.

## Em discussão (sem fechamento)

- Unificar ou separar a entidade "solicitação de validação" entre aplicativo e WhatsApp. A Thaiana defende uma só (hoje só pode haver uma aberta por pessoa). A Talita defende entidades separadas, para reduzir o impacto no aplicativo.
- Se o analista da dúvida deve voltar ao mesmo analista depois da resposta do gerente. O Felipe Brito prefere uma fila comum. O Braida diz que é configurável.
- Resposta síncrona no Maria/WhatsApp contra fila de até 24 horas no aplicativo, e o tempo de análise aceitável (30 ou 15 minutos). O Felipe Brito teme que a espera seja um problema. O Braida propôs horário de funcionamento da mesa, consultável pelo Maria.
- Validação periódica e "taxa de confiança do canal" (Braida): o GovBR vale 80%, a biometria 100%, e a confiança decai com o tempo. Cada dado exige um nível. Pode incluir pergunta aleatória em vez de refazer o ID Verde. O Diogo sugeriu confirmar por código em outro canal. O Icaro lembrou do TTL e de alertar quando o mesmo usuário se autentica em dois canais em poucos minutos.
- Usar o Verde como fonte de mais fotos para comparar com o documento. O Icaro defende e o Braida vê como melhoria futura, opcional.
- O órgão (defensor ou servidor) poder validar pontualmente uma pessoa remota pelo prontuário. O Felipe Brito aceita só "validar", sem "negar". Falta definir como tirar o CPF da fila da CRC quando for validado no Verde.
- Registrar a verificação no prontuário do assistido e no Verde (o Felipe Brito diz que tem que registrar; a Thaiana diz que, com a mesma estrutura, aparece no Verde).
- Maria atendimento ter o ID Verde como terceira opção de autenticação, em piloto restrito. O Felipe Brito vê como "terceira onda" de teste.
- Usar a base antiga da CRC (aceitos e negados segurando documento) para validar o face match. A Talita diz que esses dados foram excluídos. Há restrição de permissão e de LGPD.
- Vieses dos modelos pré-treinados (raça, entre outros) e licença dos modelos. O Braida precisa de diversidade de voluntários e dos documentos deles.

## Sem dono

- Mapear em quais serviços e momentos do WhatsApp deve haver validação (o Felipe Brito sugeriu a EP, sem certeza de que terá fôlego; a Talita sugeriu a Thaiana, que conhece o fluxo).
- Definir o papel da "confiança do canal" como protocolo geral (modelo de dados com política de acesso). O Braida quer discutir, sem prazo.
- Alinhar com a Adriana João (LGPD) o treinamento dos modelos e o uso dos dados, depois de uma terceira reunião mais madura. O Diogo e o Felipe Brito citaram, sem responsável.
- Futuro portal do assistido como mais um canal (Diogo), sem responsável.
- Definir o plantão e o horário da mesa da CRC. O NAD funciona em horário maior que a CRC (Felipe Brito).

## Em andamento

- ID Verde: protótipo funcionando, API documentada e modelos no estágio de baseline, com evolução prevista para 2027 (Braida).
- Troca do Verde para o recesso: 18/12 às 16h (Felipe Brito).
- Substituição da validação pelo ID Verde no aplicativo: a Talita fará as issues de substituição, sem entrar em sprint ainda.
- Hoje 4 pessoas ainda validam diariamente na CRC, apesar da queda de 60% em dois meses. O WhatsApp tem cerca de 8.000 acessos por dia (Felipe Brito).

## Próximas etapas

- [ ] [Thaiana Lima] Levantar os pontos do fluxo do WhatsApp (chatbot) em que pedir validação, replicando os do aplicativo. Primeiro, quando houver acesso a dado sensível. Prazo: antes de 13/01/2027.
- [ ] [Talita Ribeiro] Analisar o impacto de usar a mesma estrutura de solicitação de validação para mais de um canal, e criar as issues de substituição da solicitação atual pelo ID Verde, com o mínimo de mudança no banco. Prazo: antes de 13/01/2027. A Talita sai de férias e passa tudo à Thaiana.
- [ ] [Filipe Braida do Carmo] Apresentar o processo de testes (locais e presenciais), o cronograma e o desenho de diversidade. Prazo: 13/01/2027.
- [ ] [Filipe Braida do Carmo] Ver mecanismo para remover um CPF da verificação quando a pessoa for validada fora do ID Verde, e o vencimento da verificação (12 ou 24 horas, a confirmar). Sem prazo.
- [ ] [Felipe Martins Costa Brito] Organizar voluntários da Defensoria (cerca de 216) para o pré-teste, em faixas de horário, e avaliar o tempo de análise da equipe. Sem prazo, antes do teste. Planeja pôr um servidor, e não um estagiário, nos testes.
- [ ] [Camila Maura Moreira da Silva] Convite da reunião de 13/01/2027, 15h às 17h (já enviado). Prazo: 13/01/2027.
- [ ] [Grupo] Marcar reunião com a Adriana João (LGPD) depois da reunião de janeiro. Sem responsável.

Tarefas do Icaro nesta reunião: nenhuma atribuída a ele. Ele perguntou sobre a espera síncrona, propôs a comparação com o rosto do Verde, o TTL e o alerta de dois canais, e gravou a reunião.

## Projetos e ideias citados

Acordados:

- Pré-teste interno com voluntários da Defensoria (Felipe Brito e Braida; janeiro de 2027).
- Reunião de retorno (Camila; 13/01/2027, 15h).
- Substituir a validação atual da CRC pelo ID Verde, mantendo o GovBR (Felipe Brito e Talita; sem prazo).
- Levantamento dos pontos de validação no WhatsApp (Thaiana; antes de 13/01/2027).
- Análise de impacto no aplicativo e issues de substituição (Talita; antes de 13/01/2027).
- Processo de testes e cronograma (Braida; 13/01/2027).

Em discussão:

- Unificar ou separar a solicitação de validação entre os canais.
- Taxa de confiança do canal e validação periódica (TTL, pergunta aleatória, código em outro canal).
- Fila comum na mesa, plantão e horário, e resposta síncrona contra fila de 24 horas.
- Dados do Verde (fotos) para aumentar a confiança.
- Validação pelo órgão (só "validar") e registro no prontuário e no Verde.
- ID Verde como terceira opção no Maria atendimento (piloto restrito).
- Base antiga da CRC para testar o face match (dados excluídos, LGPD).
- Vieses e licença dos modelos.

Sem dono:

- Mapeamento de serviços que exigem validação.
- Protocolo geral de confiança por canal e política de acesso a dados.
- Alinhamento com a Adriana João (LGPD).
- Portal do assistido como novo canal.
- Plantão e horário da mesa da CRC.

Em andamento:

- ID Verde (Braida): protótipo e modelos em evolução, 2027.
- Virada do Verde para o recesso, 18/12 às 16h (Felipe Brito).
- Issues de substituição da validação no aplicativo (Talita).

## Relacionado

- [[2026-10-28 - Alinhamento Requisitos Verde]]
- [[Maria - atendimento automatizado]]
