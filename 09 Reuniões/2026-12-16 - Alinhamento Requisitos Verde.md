---
tipo: reuniao
data: 2026-12-16
hora: "10:30"
convidados:
  - Diogo Leite Mesquita
  - Anderson Marinovic
  - Yann Naylor Francisco
  - Thaiana Lima
  - Gustavo Pinto
  - Camila Maura Moreira da Silva
  - Icaro Luiz Albar Eduardo
falaram:
  - Thaiana Lima
  - Anderson Marinovic
  - Camila Maura Moreira da Silva
  - Diogo Leite Mesquita
  - Icaro Luiz Albar Eduardo
projeto: Verde
fonte: https://docs.google.com/document/d/1FXrwZhqF0dKQAi76U_wvrgHnnGfu2MowMhJIG68hT8Y/edit
origem: anotações automáticas do Gemini (Google Meet)
tags:
  - reuniao
  - verde
---

# Alinhamento Requisitos Verde (16/12)

> Ata gerada automaticamente pelo Gemini no Google Meet; pode conter erros de nomes e termos. Transcrição completa em [[2026-12-16 - Alinhamento Requisitos Verde (transcrição)]].

## Resumo

Sistemas integrados, com padrões de STF ajustados e novas pautas responsivas validadas para o lançamento.  
  
**Padrões do STF e MNI**  
Adotou-se o número CNJ como padrão do sistema Verde, permitindo buscas opcionais pelo identificador interno do STF. Para intimações sem suporte via MNI, o sistema registrará o atendimento com aviso específico sobre o peticionamento incidental.  
  
**Ajustes na Pauta Responsiva**  
A pauta do dia responsiva priorizará funções essenciais, adiando telas complexas e o prontuário completo para entregas sequenciais. Decidiu-se também implementar uma opção de cancelamento direto para encaminhamentos e otimizar a exportação em PDF.  
  
**Sigilo e Integração de API**  
Criaram-se dois níveis de sigilo para comprovantes de renda, equilibrando a restrição de acesso com as normas institucionais. Alinhou-se a prioridade na entrega da API de gestão de usuários para o início do próximo ano.

## Decisões

- **Padrão de número para processos do Supremo Tribunal Federal**: Acordou-se utilizar o número do Conselho Nacional de Justiça como padrão para os processos do Supremo Tribunal Federal, exibindo o número próprio como campo adicional e permitindo buscas por ele.
- **Tratamento de intimações do Supremo Tribunal Federal**: Decidiu-se marcar as intimações do Supremo Tribunal Federal como atendidas apenas no sistema Verde, acompanhadas de um aviso explicativo para o usuário.
- **Regra de direcionamento de intimações por processo**: Ficou estabelecido que o cadastro de destinatários de intimações parte de um caso, mas a verificação posterior baseia-se no processo e na parte, sobrepondo-se a outros casos vinculados.
- **Tratamento de mudanças de instância processual**: Definiu-se que a mudança de instância configura um novo processo e um órgão distinto, não replicando automaticamente os vínculos anteriores.
- **Cronograma de lançamento da pauta do dia**: Acordou-se liberar a pauta do dia juntamente com as funcionalidades de pessoa física e jurídica, adiando o prontuário para uma atualização subsequente.
- **Fechamento de solicitação do módulo NUDAC**: Acordou-se pelo encerramento da demanda de melhorias e do módulo específico para o NUDAC, visto que os formulários atuais já atendem às necessidades operacionais.
- **Criação de níveis de sigilo para documentos**: Foi acordado estabelecer dois níveis de sigilo para documentos anexados, sendo o nível 2 o padrão restrito ao órgão atual e o nível 1 acessível por qualquer perfil de defensor.

## Próximas etapas

- [ ] [Thaiana Lima] Pesquisar a estrutura dos portais do STF: para verificar se possuem dois portais distintos e se o comportamento do sistema se assemelha ao do STJ.
- [ ] [Thaiana Lima] Adicionar um aviso de marcação de atendimento nas intimações do STF: informando aos usuários que as intimações respondidas serão marcadas como atendidas apenas no sistema Verde e não no portal do tribunal.
- [ ] [Thaiana Lima] Verificar o status da issue de alerta de atendimento futuro: junto com a equipe da Talita para avaliar se a funcionalidade já está desenvolvida e pode ser incluída no pacote da pauta do dia.
- [ ] [Thaiana Lima] Revisar a issue de desmarcação de agendamentos pelo próprio órgão: de 2023 para verificar a necessidade de incluir novas origens como WhatsApp e site e suas respectivas notificações antes de subir junto com a responsividade.
- [ ] [Thaiana Lima] Fechar a issue sobre melhorias específicas na pauta do dia do NUDAC: no backlog devido à despriorização da demanda até que surja uma necessidade específica.
- [ ] [Thaiana Lima] Conversar com a equipe e com Gustavo: para avaliar a troca de uma demanda da sprint atual da API Integra pela alteração no retorno de dados de usuário com nome, e-mail e cargo solicitada por Caio para controle de licenças antes do vencimento do contrato em 1 de março.
- [ ] [Diogo Leite Mesquita] Verificar a integração do STF com outros órgãos: para entender como essas instituições estão lidando com a resposta de intimações via MNI.
- [ ] [Diogo Leite Mesquita] Esclarecer a limitação de resposta de intimação no STF: junto à pessoa do tribunal que forneceu a informação original sobre a ausência do método no MNI.
- [ ] [ANDERSON MARINOVIC] Consultar a equipe de tutela sobre o acesso aos módulos: enviando a lista dos 48 núcleos especializados da capital para Flávia e o coordenador Dr. Fábio decidirem sobre a liberação das funcionalidades.
- [ ] [ANDERSON MARINOVIC] Verificar o uso do parâmetro representativo de controvérsia na protocolização: com Ana Carolina Clen para confirmar se a Defensoria utiliza esse campo ao protocolar via MNI.
- [ ] [Sem dono] Exibir o número próprio do STF e o ministro relator nos dados do processo: mantendo o número CNJ como padrão principal do sistema Verde e adicionando campos extras nas telas de consulta, árvore e caso processual.
- [ ] [Sem dono] Implementar busca simplificada pelo número próprio do STF: permitindo que o usuário localize o número CNJ correspondente do processo sem habilitar funcionalidades completas como criação de caso ou pessoa nessa consulta.
- [ ] [Sem dono] Configurar o direcionamento automático de intimações por processo e parte: desvinculando a regra do caso específico após o cadastro inicial e mantendo o encaminhamento independente em casos duplicados ou desmembramentos, exceto quando houver mudança de instância.
- [ ] [Sem dono] Priorizar telas simples no pacote inicial da pauta do dia: adiando telas complexas e acopladas a formulários de ofício, como emissão de ressalva e encaminhamento de assistidos, para uma segunda etapa de entregas.
- [ ] [Sem dono] Confirmar a realização das reuniões de requisitos dos dias 23 e 30: com Thaiana Lima e Anderson Marinovic devido ao recesso de final de ano.
- [ ] [Sem dono] Implementar ordenação alfabética e campo de busca no filtro de assuntos da nova tela responsiva de pauta do dia: para facilitar a localização de itens em listas extensas pelos usuários.
- [ ] [Sem dono] Alinhar com o Braider o envio do nível de sigilo: classificando automaticamente como sigilo 1 os documentos de comprovação de renda originados no pré-atendimento para integração com o sistema Verde.
- [ ] [Sem dono] Criar os níveis de sigilo 1 e 2 no sistema Verde: aplicando o sigilo 1 inicialmente aos comprovantes de renda com acesso liberado ao órgão de origem e a qualquer perfil de defensor, enquanto o passivo atual permanece restrito como sigilo 2 apenas ao órgão responsável.
- [ ] [Sem dono] Adequar a API de integração de usuários: para retornar nome, e-mail e cargo nas opções de defensor, servidor ou residente a fim de permitir a gestão de licenças nos painéis administrativos entre janeiro e fevereiro.
- [ ] [CAMILA MAURA MOREIRA DA SILVA] Enviar e-mail para Talita: a fim de verificar o andamento dos encaminhamentos e estudos sobre a estrutura de registros de logs no sistema Verde para os painéis de produtividade.
- [ ] [ICARO LUIZ ALBAR EDUARDO] Enviar mensagem para Gustavo: para verificar a posição do backlog de requisitos faltantes dos projetos de pré-atendimento de varas e ID Verde antes da reunião do dia seguinte.

## Detalhes

### Padrão de Numeração de Processos do STF

 Thaiana Lima apresentou questionamentos levantados por Talita sobre a exibição de números de processos do STF, destacando a coexistência entre o número próprio e o número CNJ. ANDERSON MARINOVIC defendeu a adoção exclusiva do número CNJ como padrão padronizado em todo o sistema Verde, alinhando ao procedimento anterior adotado no STJ, embora Thaiana Lima e ANDERSON MARINOVIC tenham concordado na conveniência de exibir opcionalmente o número interno do STF em campos extras ou na árvore de processos. ANDERSON MARINOVIC consultou colegas sobre a relevância do dado e validou com Ana Carolina Clen a manutenção do padrão CNJ, acordando-se também em viabilizar a busca específica de processos pelo número interno do STF para facilitar a localização do CNJ correspondente.

### Incompatibilidade de Resposta de Intimações do STF via MNI

 Thaiana Lima apontou que o STF não possui suporte técnico para resposta de intimações via MNI, gerando dúvidas operacionais na Defensoria. Diogo Leite Mesquita sugeriu pesquisar alternativas e verificar como outros órgãos integrados ao STF lidam com a situação, enquanto ANDERSON MARINOVIC ressaltou a importância crítica da resposta de intimações. Após consulta a ferramentas de inteligência artificial, ANDERSON MARINOVIC e Thaiana Lima alinharam que a solução será permitir o peticionamento incidental padrão, registrando a intimação como atendida apenas no Verde com um aviso específico ao usuário informando que a baixa não ocorrerá diretamente no portal externo.

### Funcionalidade de Encaminhamento Indevido de Intimações no STF

 Thaiana Lima questionou se as intimações direcionadas incorretamente no STF poderiam ser tratadas por engano, mecanismo existente em outros tribunais. ANDERSON MARINOVIC confirmou, com base em orientações de Ana Carolina Clen da coordenação cível, que erros de direcionamento interno ocorrem e que as mesmas regras aplicadas no STJ podem ser replicadas para o STF, validando o uso da funcionalidade de encaminhamento por engano.

### Acesso ao Módulo de Tutela por Núcleos Especializados

 Thaiana Lima apresentou uma listagem contendo 48 órgãos que abrangem núcleos especializados e atendimento na região da capital para definir quais terão acesso ao módulo de tutela e à respectiva árvore de processos. ANDERSON MARINOVIC indicou que a lista deve ser encaminhada para Flávia e ao coordenador Dr. Fábio para análise conjunta, garantindo a validação da permissão desses órgãos específicos.

### Desvinculação de Regras de Intimação entre Casos e Processos

 Thaiana Lima e Talita avaliaram a necessidade de simplificar os impactos da migração de dados, propondo que a regra de destinatário de intimação para uma parte específica seja vinculada diretamente ao processo e não estritamente a um caso individual, mitigando problemas decorrentes de casos duplicados ou desmembrados. ANDERSON MARINOVIC ponderou que a criação inicial do caso é necessária para o fluxo, mas concordou que, uma vez cadastrada a preferência de um órgão para um processo e parte, esta regra de direcionamento funcionará como regra principal e sobrepõe-se a casos criados posteriormente.

### Tratamento de Desmembramentos e Mudança de Instância em Processos

 Thaiana Lima e ANDERSON MARINOVIC discutiram os reflexos do desmembramento de processos em múltiplos órgãos, concluindo que a regra geral deve acompanhar o processo, embora divisões complexas possam exigir verificação específica por parte ou final. Sobre a subida de instância, ANDERSON MARINOVIC destacou que a mudança representa um processo novo e um órgão totalmente distinto, descartando o reaproveitamento automático da regra de destinatário da primeira instância.

### Parâmetro de Representativo de Controvérsia no MNI

 Thaiana Lima questionou o significado do parâmetro de representativo de controvérsia exigido pelo MNI na protocolização, sem clareza jurídica sobre sua utilidade na Defensoria. Ana Carolina Clen esclareceu posteriormente que o dado pertence ao rito de recursos repetitivos e foi considerado importante, embora dispensável caso sua implementação técnica se mostre muito custosa ou difícil.

### Adaptação de Telas Complexas na Pauta do Dia Responsiva

 Thaiana Lima exibiu protótipos atualizados da pauta do dia com novos ícones, links para prontuários, presença, falta e menus de opções, debatendo quais funcionalidades adicionais de telas complexas (como emissão de ressalvas, ofícios e encaminhamento de assistidos) deveriam integrar o primeiro pacote. CAMILA MAURA MOREIRA DA SILVA e ANDERSON MARINOVIC avaliaram que telas muito complexas e dependentes de formulários detalhados devem ser deixadas para um segundo plano para não atrasar o lançamento, mantendo a necessidade de abertura em tela específica devido à estrutura de emissão de documentos.

### Estratégia de Lançamento do Prontuário e Integração de Pessoa

 Thaiana Lima propôs separar o lançamento do prontuário completo da pauta do dia para evitar atrasos no cronograma, visto que o prontuário engloba fichas de pessoas, conjuntos de casos, abas de ocorrências e audiências. CAMILA MAURA MOREIRA DA SILVA concordou que focar na pauta do dia integrada às funções de pessoa física e jurídica (busca, criação, edição e visualização) viabiliza uma entrega mais ágil, enquanto o prontuário será desenvolvido e implantado em uma subida sequencial subsequente.

### Otimização na Exportação de PDF da Pauta do Dia

 Thaiana Lima e CAMILA MAURA MOREIRA DA SILVA discutiram a exportação em PDF da pauta do dia, amplamente utilizada por núcleos e pelo núcleo digital para organização diária impressa. Foi apontado que o layout atual ocupa muito espaço horizontal por agendamento, sugerindo-se a adoção de um formato paisagem moderno similar ao utilizado no CD dica para otimizar o aproveitamento do espaço em papel.

### Alertas de Atendimentos Futuros e Backlog

 Thaiana Lima pontuou que itens remanescentes do backlog, como a exibição de alertas sobre a existência de atendimentos ou agendamentos futuros ativos para evitar duplicidades no atendimento presencial, devem ser analisados, enquanto os alertas de negativa de gratuidade estão programados para subir antes da responsividade.

### Alerta de agendamentos futuros na pauta

 Thaiana Lima apresentou a funcionalidade de alerta para agendamentos futuros ativos de assistidos, discutindo se a antecipação de um atendimento por um órgão poderia gerar conflitos institucionais com outras varas ou órgãos. CAMILA MAURA MOREIRA DA SILVA problematizou o impacto de um órgão antecipar um atendimento sem que o outro seja devidamente informado sobre a queda do agendamento original. Thaiana Lima verificará o status dessa demanda com Talita para avaliar o desenvolvimento e o comportamento real esperado.

### Melhorias na busca e ordenação de assuntos na pauta

 Thaiana Lima abordou a falta de ordenação alfabética e de ferramentas de busca na lista de assuntos ao configurar pautas, uma melhoria solicitada no ano anterior. CAMILA MAURA MOREIRA DA SILVA sugeriu aplicar essa melhoria diretamente nas novas telas de pauta em desenvolvimento, em vez de investir esforço nas telas antigas. Thaiana Lima concordou em avaliar a inclusão dessa melhoria no novo pacote de telas.

### Permissão para órgãos desmarcarem agendamentos externos

 Thaiana Lima discutiu a solicitação de permitir que administradores de órgãos desmarquem agendamentos feitos por canais como CRC, aplicativo, WhatsApp e site. CAMILA MAURA MOREIRA DA SILVA alertou que isso poderia gerar conflitos com o sistema MARIA, que reaproveita a estrutura de agendamentos para gerar casos não processuais. Thaiana Lima sugeriu criar uma regra de exceção para a origem MARIA, e CAMILA MAURA MOREIRA DA SILVA manifestou apoio à liberação da funcionalidade para os demais órgãos. Thaiana Lima se comprometeu a revisar a ISO de 2023 para incorporar novas notificações de canais como o WhatsApp.

### Opção de cancelamento para encaminhamentos comuns e de urgência

 Thaiana Lima apontou uma limitação atual em que a remoção da urgência de um encaminhamento apenas o transforma em um encaminhamento comum, sem opção de exclusão ou cancelamento direto. CAMILA MAURA MOREIRA DA SILVA concordou que a inclusão de uma opção de cancelamento é válida e segue a mesma lógica aplicada aos agendamentos externos.

### Avaliação e encerramento do módulo NUDAC

 Thaiana Lima levantou uma demanda antiga sobre a criação de opções e atalhos específicos na pauta do dia para NUDAC. CAMILA MAURA MOREIRA DA SILVA destacou que o formulário atual do DAC tem atendido bem às necessidades de trabalho e que nenhuma nova demanda sobre um módulo específico foi reportada recentemente. Diante de outras prioridades institucionais, CAMILA MAURA MOREIRA DA SILVA sugeriu não abrir frentes para o NUDAC no momento, levando Thaiana Lima a propor o encerramento desta ISO específica.

### Acompanhamento de projetos prioritários e registros de logs

 CAMILA MAURA MOREIRA DA SILVA mencionou uma reunião anterior com Gustavo e Talita sobre a estrutura de dados de registros para painéis de produtividade em VERDE, aguardando retorno de Talita. ICARO LUIZ ALBAR EDUARDO cobrou o andamento do backlog para os projetos de pré-atendimento de varas e ID VERDE, destacando a importância de reuniões gerais de alinhamento com a participação de Talita e Gustavo.

### Planejamento de reuniões de requisitos de fim de ano

 Thaiana Lima propôs a realização de reuniões de requisitos nas próximas duas quartas-feiras, dias 23 e 30. ANDERSON MARINOVIC e Diogo Leite Mesquita questionaram a utilidade prática de realizar encontros na semana de festas de fim de ano devido à baixa disponibilidade, ficando a confirmação pendente de avaliação de utilidade pela equipe.

### Discussão sobre níveis de sigilo em documentos de renda

 ANDERSON MARINOVIC relatou um embate na corregedoria envolvendo Fátima, Suyan de EPD e Adriana João sobre a aplicação de sigilo em comprovantes de renda anexados no VERDE. Suyan argumentou que a orientação da EPD de sigilo restrito dificultava o trabalho de outros órgãos, enquanto Adriana João defendeu a confidencialidade rigorosa para proteger o assistido. Como solução intermediária alinhada aos padrões de EPROC e PJE, propôs-se a criação de dois níveis de sigilo: o nível 2, mantendo o padrão restrito ao órgão atual, e o nível 1, permitindo o acesso pelo órgão e por qualquer perfil de defensor.

### Especificações técnicas para a implementação do sigilo

 Thaiana Lima e CAMILA MAURA MOREIRA DA SILVA discutiram com ANDERSON MARINOVIC a necessidade de ajustar o Brider e o cadastro ou prontuário para que documentos originados em MARIA já tragam a informação de sigilo. ANDERSON MARINOVIC confirmou que os dados passivos existentes permanecerão como sigilo nível 2, enquanto os novos cadastros contarão com a opção de escolha entre o nível 1 e o nível 2. Diogo Leite Mesquita sugeriu avaliar se a regra poderia ser genérica para outros tipos de documentos, e ANDERSON MARINOVIC concordou que iniciar com comprovantes de renda e expandir depois é o caminho adequado.

### Integração de API para controle de licenças e gestão de usuários

 ANDERSON MARINOVIC apresentou uma solicitação de Caio para incluir nome, e-mail e cargo (defensor, servidor ou residente) na integração de API, visando a gestão de licenças e um novo contrato com AJAI previsto para março de 2027. CAMILA MAURA MOREIRA DA SILVA ressaltou que essa entrega é de alta prioridade para janeiro ou fevereiro. Thaiana Lima avaliou a sprint atual da API e concordou em conversar com a equipe e com Gustavo para substituir uma tarefa existente e garantir a entrega no prazo exigido.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)
