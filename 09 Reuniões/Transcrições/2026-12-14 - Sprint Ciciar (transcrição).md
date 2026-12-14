---
tipo: transcricao
data: 2026-12-14
reuniao: "[[2026-12-14 - Sprint Ciciar]]"
tags:
  - transcricao
  - sprint
  - ciciar
---

# Sprint Ciciar: transcrição (14/12)

> Transcrição automática do Google Meet; pode conter erros. Ata: [[2026-12-14 - Sprint Ciciar]]. Encerrada após 00:42:44.

### 00:02:21

**Elaine Duarte Nunes:** Boa tarde. Acho que a gente tá, acho que estamos todos, né? Tá faltando alguém? Não,

**Diogo Leite Mesquita:** Boa tarde. Acho que do lado da Defensoria estamos todos,

**ICARO LUIZ ALBAR EDUARDO:** บ

**Diogo Leite Mesquita:** tá pessoal? quando quiserem.

**Elaine Duarte Nunes:** Marcus.

**Marcus Vinicius Coutinho Parreiras:** Tá ótimo.

**Elaine Duarte Nunes:** Falta.

**Marcus Vinicius Coutinho Parreiras:** Então,

**Elaine Duarte Nunes:** Beleza.

**Marcus Vinicius Coutinho Parreiras:** no nosso lado também já estamos todos, então que podemos começar.

**Bruno Teixeira:** M.

**Marcus Vinicius Coutinho Parreiras:** Eh, primeiramente, boa tarde novamente, eh, a todos, não sei, todos estavam quando um pouco antes. Eh, vamos dar início, então, a nossa apresentação do sprint eh 68. Todos conseguem ver a tela? Eh,

**Diogo Leite Mesquita:** G

**Marcus Vinicius Coutinho Parreiras:** então tá ótimo. Então, eh, o nosso é a nossa agenda para hoje, né? Vai começar pelo pelo projeto de aviso de prisão. A gente vai falar do classificador depois da detecção eh de crime de ondo, depois do projeto de honoráve.

### 00:03:21

**Marcus Vinicius Coutinho Parreiras:** Eh, e temos uma uma dúvida no final para discutir com vocês em relação eh a a um a a uma data eh que a gente precisa entender eh a prioridade de vocês nesse momento. Eh, para terminar uma última etapa do clubes que a gente vai comentar um pouquinho mais adiante. Pode passar, por favor.

**Miguel Santos de Araujo do Nascimento:** Eh, boa tarde. Então, a gente estava falando com o pessoal da Infra essas últimas semanas sobre a questão de subir o classificador de prisão, internação em produção e foi já foi dado o deploy no ambiente de release, que é o último ambiente que vai antes de produção para a gente poder fazer teste. Tava, a gente fez os testes também, tava funcionando e hoje tá agendado para ser o deploy do classificador em produção. Depois dessa de subir o classificador em produção, ainda tem essa questão de ver as rotinas para poder mandar que enviar os processos que devem ser classificados ao classificador, igual é feito com CCA e o honorários.

### 00:04:35

**Miguel Santos de Araujo do Nascimento:** E tem também a questão da rotina de periodicidade também precisa ser implementada. Pode passar. e também uma demanda que sim.

**Elaine Duarte Nunes:** Posso falar uma coisinha em relação a isso? O Depoy eh ficou para quarta-feira. Manel achou melhor para não embolar com alguma coisa que vai ser ouvir hoje. E enquanto esse terceiro item, né, as rotinas dos jovens, né, não tiverem concluído, não tem dado em produção. E aí não sei se a Defensoria tá entendendo isso bem. Certo. Eh, tava falando era melhor,

**Miguel Santos de Araujo do Nascimento:** Sim,

**Elaine Duarte Nunes:** né?

**Miguel Santos de Araujo do Nascimento:** isso sim, porque o a rotina a rotina é que envia o processo pro classificador enviar. Então, enquanto não tiver essas rotinas, o classificador não consegue receber esses processos para poder enviar pro banco.

**Elaine Duarte Nunes:** Eh, só colocando para defensoria o que eu entendi, isso tem alterações em jogos, que é do MMI, né?

### 00:05:46

**Elaine Duarte Nunes:** E tem também um jogo novo que a Taiana ainda vai definir que é que você se desenvolver, tá? Yeah.

**Miguel Santos de Araujo do Nascimento:** Eh, então voltando, uma demanda que foi levantada um tempo atrás também era questão de ter aviso de prazo diferente para quando fosse um crime de onda no processo. Mas a gente já começou a ver isso também nos metadados do processo. Alguns processos têm o a capitulação nos metadados, como tem esse exemplo aí que ele apresenta um hom qualificado, o artigo 121 do Código Penal. pode passar e a gente pode verificar a definição da lei. Tem essa lei aí 8072 que a gente viu que era a que define crimes ediondos. A gente pode pegar o a captulação que ocorreu no processo e comparar, ver se consta numa algum desses artigos aí dessa lei, se conta nessa lei e também quais os artigos que contam. pode passar. Só que tem um detalhe que nem todos os processos possuem esse metadado com a capitulação.

### 00:07:07

**Miguel Santos de Araujo do Nascimento:** E além disso, os que a gente viu, ele só informa capitulação, mas não distingue qual ré tá enquadrado em cada crime. Se então, se tiver um caso com vários réus e várias capitulações, os metadados não vão informar qual réu tá enquadrado em qual. caso tenha alguma diferença entre eles, mas para contornar isso, a gente pode recuperar o crime cometido por um réu a partir dos documentos. Pode passar. Então, começamos a fazer uma análise de alguns documentos para identificar os tipos que apresentam essa capitulação e podemos extrair os crimes desses documentos para verificar se em essa lei de crimes ediondos e também aqueles três t que foram mencionados h algumas reuniões atrás de tráfico, tortura e terrorismo. Também temos essas leis, podemos verificar. Tem aí as definições do site do Planalto pra gente poder comparar. Pode passar. Aqui tem alguns exemplos de guia de recolhimento que esse da esquerda ali só tem um artigo, o artigo 33 da lei de drogas, mas o outro também ele tem várias captulações.

### 00:08:26

**Miguel Santos de Araujo do Nascimento:** Ah, a gente pode pegar essas captulações e comparar para ver se tem se alguma delas remete a um crime de onda. Pode passar. Aí também guias de recolhimento definitiva e provisória para esse tipo de documento. Talvez não seja tão importante assim, porque quando tem uma guia definitiva ou provisória, isso não tem mais aquela preocupação de aviso de prazo. Mas se por alguma questão a gente precisar eh classificar nesse caso também a gente pode detectar nesses documentos. Pode passar. Eh, comunica prisão também. Nem todos os réus ele informa em qual artigo o réu tá em curso, mas nos que estiverem a gente pode extrair esses dados também. Aí tem aí o mesmo exemplo do Marcel que foi enquadrado em vários artigos também. Pode passar. Eh, registro de ocorrência. Ele também forma a as leis da captulação do réu.

### 00:09:30

**Miguel Santos de Araujo do Nascimento:** Pode passar. E aí tem essas dúvidas que ficaram se eu encontrei esses artigos que remete a mediondo. E eu queria saber se precisamos olhar só esses artigos em específico ou se tem outros que vamos que a gente tem que ficar de olho também ou se encontrando a lei já podemos marcar como crime de ondo, dependendo do como tiver as definições na lei. Eh, se para essa questão do aviso de prazo precisa distinguir com essa precisão toda se o se artigo específico remete um crime deonda ou não. O Dr. Anderson acho que não tá na reunião hoje.

**Diogo Leite Mesquita:** Ô, não tá, Miguel. Ele tá em outra agenda. A Dra. Maria também pediu, desculpa, ela tá em outra agenda. Eu vou te pedir duas coisas, um para você considerar então nesse momento eh eh essa disposição e me mandar essa dúvida por e-mail, pode ser?

**Miguel Santos de Araujo do Nascimento:** Sim.

**Diogo Leite Mesquita:** Porque aí eu repasso aqui internamente para algumas pessoas que talvez possam responder.

### 00:10:46

**Diogo Leite Mesquita:** Pode ser assim, Miguel.

**Miguel Santos de Araujo do Nascimento:** Sim. Depois eu mando e-mail para eh pode passar. É, tem essa questão também. Eu vou mandar por e-mail também que quando, por exemplo, o processo tem mais de um réu e crime, aquele que eu mencionei, por exemplo, três réus dois crimes, sendo que um deles é ediondo, o outro não, se precisa dessa discriminação de de qual foi ediondo ou não, de qual ré, ou se a gente pode marcar tudo o ediondo justamente para essa questão do aviso de prazo de já que a princípio essa distinção do crime deiono seria só por essa preocupação com aviso de prazo. Então, eh, eu queria saber também se precisa ter essa precisão toda ou se podemos só marcar como crimeo depois que encontrando a uma lei de crime de nos metadados. Pois eu vou encaminhar essa por e-mail também. Eh, pode passar.

**Diogo Leite Mesquita:** He.

### 00:11:51

**Miguel Santos de Araujo do Nascimento:** Tem essa questão também da iso que o Marcus falou no começo do da das rotinas que a gente que vão ser necessárias para enviar os processos ao classificador, mas que eu entrei em contato com a equipe de EP e falaram que a equipe do banco já tinha tarefas para priorizar para essa sprint deles que vai terminar agora dia 22. Mas se essa questão do classificador de prisão for prioridade para conversar com vocês, para ver a possibilidade de fazer alguma reordenação para deixar alguma para depois e priorizar essa questão

**Diogo Leite Mesquita:** Eh,

**Miguel Santos de Araujo do Nascimento:** das rotinas. Não sei se ficou claro que eu quis dizer.

**Diogo Leite Mesquita:** eu não entendi qual que seria a decisão sobre as rotinas. Eu entendi que não vai não vai ter no início, vai tá um pouco zerado, mas tô entendendo que em 90 dias eh estaria pegando os casos, né, porque é um alerta para 90 dias. Então, como a gente tá pegando só os novos, não teria problema.

### 00:12:57

**Diogo Leite Mesquita:** A não entendi qual que é a decisão da rotina que a gente tem que tomar.

**Miguel Santos de Araujo do Nascimento:** É porque o seguinte, o como o pessoal do banco tem essa sprint deles para priorizar as tarefas até dia 22, pelo que eu entendi, eles só poderiam começar tá a fazer, a implementar essas rotinas depois dessa sprint no dia 22. Então, se essa questão do classificador for uma prioridade para tentar ver alguma tarefa que eles podem deixar para depois para priorizar a implementação dessas rotinas para enviar pro classificador.

**Diogo Leite Mesquita:** Se puder deixar pronto para a gente poder tomar essa decisão no início da sprint, é que o melhor caso e aí o pessoal de banco lembrar isso, a gente normalmente a gente toma decisão, né, tendo essas atividades pontuadas e a gente toma decisão lá. Mas eu tô entendendo porque isso impacta, essa decisão deles lá impacta em vocês aqui ou não?

**Miguel Santos de Araujo do Nascimento:** Eh, então, no caso, a decisão seria da Defensoria para ver se tem alguma tarefa que eles podem deixar para depois. Foi o que eu entendi, porque aí o pessoal do banco já faz essa questão da rotina primeiro, que aí quando subir paraa produção, o classificador já vai poder receber os processos.

### 00:14:17

**Diogo Leite Mesquita:** Não, perfeito.

**Miguel Santos de Araujo do Nascimento:** Aí,

**Diogo Leite Mesquita:** Acho que a Elane ia falar, mas Elane, a gente só vai conseguir ter essa visão quando a gente conseguir ver todas as atividades, entendeu? Normalmente isso é isso é abertura de sprints.

**Elaine Duarte Nunes:** Entendi, entendi. Então, então o que a gente vai o pessoal ficou meio preocupado de ter que desenvolver agora. Então vamos seguir o fluxo normal. dia 22 fecha um sprint de banco e abre quais que vocês acharem prioritário em relação a prisão, entendeu? O que o que ficou uma dúvida é se prisão tem uma urgência tão grande a ponto de precisar mexer nas pintas de dados. Так. termina dia 22, entendeu?

**Diogo Leite Mesquita:** Mas é difícil saber aqui agora se

**Elaine Duarte Nunes:** Pois é. Não, a a B, a Taiana ainda tá ainda tá eh validando isso e criando sprint nova. Tem uma sprint nova para ela criar

**Diogo Leite Mesquita:** a gente verifica então quando tiver mais tá

### 00:15:22

**Elaine Duarte Nunes:** 22, né? Dia 22, certo? continua o espírit normal e dia 22 a gente avalia isso com todas as o conhecimento de causa de escura, né? Mas aí lembrando que prisão vai ficar sem dados. Prisão mesmo a visão mesmo indo paraa produção vai ficar sem dados por causa do Jord. OK.

**Diogo Leite Mesquita:** Isso já vai subir quando a parte de interface já subiu.

**Elaine Duarte Nunes:** Não, aviso de prisão, Miguel, aquele teu slide primeiro é só aviso de prisão, né? Que vai entrar agora que era hoje que passou paraa quarta,

**Miguel Santos de Araujo do Nascimento:** Isso.

**Elaine Duarte Nunes:** tá? É o qu? Responde aí, por favor. Classificador.

**Diogo Leite Mesquita:** A a interface do aviso de prisão vai entrar hoje. É isso?

**Elaine Duarte Nunes:** Quarta-feira era hoje para

**Diogo Leite Mesquita:** Tá.

**CAMILA MAURA MOREIRA DA SILVA:** Quando ele diz interface eh na naquela tela inicial do verde,

**Diogo Leite Mesquita:** verde. aqui.

**CAMILA MAURA MOREIRA DA SILVA:** mas eu já tenho, já consigo ver prisão 90 dias.

### 00:16:33

**Elaine Duarte Nunes:** vocês conseguem mostrar o que que entraria hoje em produção, gente? Eu também eu fico confuso. Vocês conseguem? Tão preparados para mostrar?

**Lucas de Oliveira Nobrega:** Não, porque essa questão que vai entrar em produção seria só um novo end point pra gente conseguir salvar o registro no banco. A parte de interface de como vai aparecer na tela do verde. Isso a gente não sabe. Так.

**Miguel Santos de Araujo do Nascimento:** É, isso não é da nossa equipe.

**Elaine Duarte Nunes:** Então deve tá no vezo, mas sem dados, não é, Camila? Acho que não aparece um dado aí.

**CAMILA MAURA MOREIRA DA SILVA:** Pois é, é o o Dr. Anderson chegou a perguntar isso pra gente foi na semana passada, ele viu e ele falou: "Ué, é impossível". Que acho que ele olhou na na era do júri, né? Ele chegou a olhar alguma criminal da vida e falou: "Ué, tá aqui zero, impossível tá zerado. Tá exibindo, mas tá exibido zerado.

### 00:17:29

**Elaine Duarte Nunes:** E é isso. E o Dr. Nas tem um olhar muito grande para isso de prisão, né? Sempre que tem um painel que que tem algum dado, ele sempre vai no card. E tem outra questão também,

**CAMILA MAURA MOREIRA DA SILVA:** É,

**Elaine Duarte Nunes:** a gente tá desenvolvendo desenvolvendo um painel que entrega a segunda-feira. E não tem dado para apresentar em nenhum car. Só tem uns que só tem um dado lá que a gente tá se esforçando para conseguir usar, mas só tem um carret. É a mesma questão.

**CAMILA MAURA MOREIRA DA SILVA:** pois é.

**Elaine Duarte Nunes:** Tem um painel que eu entrar em produção porque Entrou essa parte.

**Miguel Santos de Araujo do Nascimento:** M.

**CAMILA MAURA MOREIRA DA SILVA:** É aqui não é o tema da da do mais verde, né? Mas ele já tinha pedido já um tempo atrás para não exibir os cards zerados, né? que não t dados acaba um monte de coisa zerada na dá dá a entender que

### 00:18:13

**Elaine Duarte Nunes:** Não,

**CAMILA MAURA MOREIRA DA SILVA:** não tem o número na verdade.

**Elaine Duarte Nunes:** é, a gente a gente tá fazendo o que ele pediu, mas a questão é que não tem nada,

**CAMILA MAURA MOREIRA DA SILVA:** Ah,

**Elaine Duarte Nunes:** entendeu?

**CAMILA MAURA MOREIRA DA SILVA:** então a gente tá exibindo mesmo sem ter o dado. Essa é a questão.

**Elaine Duarte Nunes:** Não,

**CAMILA MAURA MOREIRA DA SILVA:** Mas enfim,

**Elaine Duarte Nunes:** acho que

**CAMILA MAURA MOREIRA DA SILVA:** isso não é reunião para essa, não é reunião para para cá. Pode continuar o Miguel. E tem mais.

**Miguel Santos de Araujo do Nascimento:** É, essa era a última dúvida de prisão, então agora é a parte honorar.

**Lucas de Oliveira Nobrega:** Eh, podemos seguir então.

**CAMILA MAURA MOREIRA DA SILVA:** Pode seguir, Ка.

**Lucas de Oliveira Nobrega:** OK. Eh, obrigado. Eh, então agora eu vou falar sobre eh a parte de honorários. Eh, o que a gente fez nessa sprint foram eh algumas melhorias no no cálculo de honorários e também a gente avançou pra parte do registro no banco de dados.

### 00:19:13
