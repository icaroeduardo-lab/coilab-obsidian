---
tipo: transcricao
data: 2026-12-23
reuniao: "[[2026-12-23 - Alinhamento Requisitos Verde]]"
tags:
  - transcricao
  - verde
---

# Alinhamento Requisitos Verde: transcrição (23/12)

> Transcrição automática do Google Meet; pode conter erros (nomes e siglas mal grafados). Ata: [[2026-12-23 - Alinhamento Requisitos Verde]]. Duração: cerca de 01:50.

### 00:00:49

**Diogo Leite Mesquita:** Bom dia, pessoal. Não sei se a gente tá esperando mais alguém, mas acho que da Defensoria estamos aqui.

**Talita Ribeiro:** Eh, assim, tudo bom, gente? Então, vamos começar. A gente tem algumas coisas, eu tenho algumas coisas pontuais para tratar com vocês hoje, mas para destravar algum algumas coisas que eu tenho feito. Eh, acho que o primeiro ponto que eu ia conversar é com a Camila, né, perguntando para ela assim, eh, da questão do fluxo do pré-atendimento, assim, a gente já desenvolveu o o que eu tô entendendo que tá pendente, que talvez a gente você colocou lá na nos projetos prioritários, era que a gente pudesse trazer o os documentos do pré-atendimento para dentro do caso sem ter que esperar pela hã pela responsividade, né?

**CAMILA MAURA MOREIRA DA SILVA:** Sim, correto.

**Talita Ribeiro:** E e aí a ideia seria eh eu vou pedir pro pro Vanderlei fazer uma proposta então de tela já na tela que a gente tem. E a ideia seria trazer somente os relacionados, os pré-atendimentos relacionados ao caso ou você acha que vale a pena a gente trazer também aqueles que estão vinculados ao assun ao mesmo assunto do caso?

  

### 00:02:16

**CAMILA MAURA MOREIRA DA SILVA:** Hã, eu acho que é o caso, né? faz sentido serulados ao caso, até porque ela tem ele, o usuário verde ainda assim consegue ter acesso ao prontuário e então estarão todos ali.

**Talita Ribeiro:** Porque assim, a gente tem dentro do contexto do CNP, isso fácil, porque a gente tem um agendamento que tem a vínculo com pré-atendimento direto, né? Então, o centro agendamento associado a um CNP. Agora o CP, a forma como a gente tinha até conversado com Braida de ele implementar lá, ele dá a opção da pessoa informar os os casos associados, mas No. é obrigatório, então não necessariamente para varas ele vai preencher, isso vai ser exibido lá. Agora, se a gente poderia associar, se a gente quisesse associar tanto o caso ou assunto, pode ser que a gente pudesse trazer alguma coisa que que tem a ver, mas eu posso fechar então que vai ser só relacionado ao caso especificamente, né?

**CAMILA MAURA MOREIRA DA SILVA:** Acho que faz sentido relacionado ao caso. Eu não sei eh se vocês eh eh existe essa possibilidade da vara convocar um assistido que não tenha um caso processual ali com ela.

  

### 00:03:28

**CAMILA MAURA MOREIRA DA SILVA:** E aí realmente esse esses esses documentos não vão por caso ela não vai poder indicar porque hoje no pré-tendimento, pelo menos na última versão do do Brad apresentou, você tem como eh informar, você pesquisa ali o nome da do assistido, quer dizer, já vem com o nome do assistido, você seleciona o caso que você tá tratando daquele assistido e aí você faz o pedido de documentos. Então você já consegue bem ou mal, eh, e também identifica o assunto.

**Talita Ribeiro:** É, é, é por isso.

**CAMILA MAURA MOREIRA DA SILVA:** É.

**Talita Ribeiro:** A, na última reunião que a gente teve, ele não tinha colocado ainda o caso. Aí eu com a gente naquela conversa que a gente teve,

**CAMILA MAURA MOREIRA DA SILVA:** Ah, tá.

**Talita Ribeiro:** eu falei para ele assim: "Olha, precisa colocar o caso aí. Aí ele ia fazer uma alteração, vou ter que conversar com ele. Ele tá off esses dias, mas vou conversar com ele." Mas ele falou que ele ia fazer, a gente só precisaria confirmar os dados.

  

### 00:04:14

**CAMILA MAURA MOREIRA DA SILVA:** Tá.

**Talita Ribeiro:** ele tem do ponto de vista de API, então só faria esses ajustes. Mas aí como lá tem a questão do assunto, aí por isso que eu trouxe essa pergunta, porque a gente poderia resolver também por assunto caso o usuário não selecionasse lá o caso, tá? Mas a gente fechando no caso também não tem,

**CAMILA MAURA MOREIRA DA SILVA:** Acho que agora para esse primeiro, para esse primeiro momento, acho que a a a usando casos já atenderia bem.

**Talita Ribeiro:** tá? Eh, aí do ponto de vista de fluxo, o que que a gente já fez, né? Então, a gente eh já implementou o recebimento dos dados. Então, vamos pensar num fluxo completo. A gente já consegue visualizar lá na tela do prontuário esses documentos vindos de eh tanto de pré-atendimento de agendamento, quanto de a gente não vai precisar fazer alteração naquela tela, porque na época quando a gente propôs, a gente já tinha pensado nisso, de ele poder receber pré-atendimento vindo de agendamento ou não. Eh, se a gente quiser evoluir, a gente poderia criar mais um agrupamento no prontuário, porque hoje o agrupamento no prontuário de pré-atendimento, ele só é relacion, deixa eu ver se eu consigo abrir aqui enquanto eu falo com vocês, tá?

  

### 00:05:30

**Talita Ribeiro:** Vocês tá em release isso, deixa eu ver. Eh, e ele só é relacionado eh a gente só tem agrupamentos pelo envio, pelo pré-atendimento, a pessoa ou atendimento, né? Então, a pessoa e faz o envio agora. Aí aparece lá aquele grupo de coisas que ela acabou de enviar de grupos e por assunto a gente não tem um agrupamento por caso ali, tá? Mas a gente tem por assunto, já consegue ver, não tem nenhuma alteração que a gente precisa fazer lá, a menos que a gente veja que a gente quer visualizar esse documento de uma outra forma com a subida de coisas para varas. Eu não sei se tem a expectativa de que já seja diferente. Só para eu alinhar assim se eu tô esquecendo alguma coisa, tá? Eh, Camila,

**CAMILA MAURA MOREIRA DA SILVA:** Não,

**Talita Ribeiro:** deixa eu entrar.

**CAMILA MAURA MOREIRA DA SILVA:** não, não recebi nenhuma perspectiva de que seja diferente,

**Talita Ribeiro:** Угуm.

**CAMILA MAURA MOREIRA DA SILVA:** não. Talita. A gente tem uma conversa, mas agora só em janeiro.

  

### 00:06:23

**CAMILA MAURA MOREIRA DA SILVA:** Acho que para uma primeira, para uma primeira versão paraa entrega funciona do jeito que a gente desenhou. A gente tem tem muito potencial essa ferramenta no final das contas, né? Ela tem muito potencial. Ela ainda tem pouca adesão dos assistidos. Eh,

**Talita Ribeiro:** Ah.

**CAMILA MAURA MOREIRA DA SILVA:** acho que a gente tá em ali perto de 15% dos que recebem o link. A maioria, mais de 90% abre, mas 15% só concluiu o envio de documentos. Então, e a média ali é de sete documentos por atendimento. Eh, então a adesão ainda não é muito alta.

**Talita Ribeiro:** A gente já, a gente já tá pedindo em só na confirmação.

**CAMILA MAURA MOREIRA DA SILVA:** Só na confirmação.

**Talita Ribeiro:** A gente tá pedindo

**CAMILA MAURA MOREIRA DA SILVA:** Eh, a gente tava pedindo antes no ato do agendamento, só que a gente tava eh com receio de estar recebendo documentos que no dia,

**Talita Ribeiro:** estão desatuados.

  

### 00:07:12

**CAMILA MAURA MOREIRA DA SILVA:** Exato. Quando a pessoa aparecesse lá no dia, fosse solicitado novos novos documentos,

**Talita Ribeiro:** Угу.

**CAMILA MAURA MOREIRA DA SILVA:** aí a pessoa fala: "Pô, mas eu já enviei esse documento". Fala: "Não, mas tá desatualizado tudo que você pediu?" Enfim, então, eh, como a gente não tinha controle ainda, não tinha não tinha tempo de fazer esse controle, a gente achou melhor eh não receber. Até porque as estatísticas estavam mostrando que as pessoas efetivamente mandam na confirmação do agendamento, ou seja, próximo do do atendimento delas. É cco dias antes. O que a gente pode melhorar é informar no ato de agendamento que serão solicitados cinco dias antes a confirma na confirmação o a antecipação de documento. A gente pode fazer isso para para

**Talita Ribeiro:** É isso que eu o que eu ia falar contigo. Então assim, a gente tá aqui, ela consegue ver, olha, pelo vê o tipo de documento, vê o envio, que é essa esse bloco e o assunto e vai funcionar tanto para varas quanto para núcleo da forma como a gente

  

### 00:08:04

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Talita Ribeiro:** tem planejado. O que a gente vai alterar agora, no caso, a gente também vai exibir específico do caso se for associado a algum caso. Se não for, não, não, isso não vai ser visto lá. Aí aqui no na pauta do dia, né, do verde, a gente já colocou as opções também. a gente já tem três, aquelas duas opções. Eu não sei a questão se foi paraa produção, né, mas a gente tinha aquela demanda aqui que foi feita, deixa eu abrir o backlog do verde, que foi feita pelo verde. Eh, de um, exibiir o link para essa tela de documentos no prontuário. Então, no prontuário aqui a gente exibia já foi

**CAMILA MAURA MOREIRA DA SILVA:** Já foi, já foi. Você pode pesquisar aí por núcleo. núcleo de família de Petrópolis que você vai ver alguns casos algumas

**Talita Ribeiro:** E aí? Ah,

**CAMILA MAURA MOREIRA DA SILVA:** algumas essas filhas de Petróp

**Talita Ribeiro:** é família, né?

**CAMILA MAURA MOREIRA DA SILVA:** é núcleo.

  

### 00:09:08

**Talita Ribeiro:** E aí tem também o núcleo

**CAMILA MAURA MOREIRA DA SILVA:** Núcleo núcleo aí. Aí aí aí vou falar de outubro aí. Entendeu? Você foi para maio? Maio não tinha ainda. Aí, aí, aí, aí. Buscar buscar não tá

**Talita Ribeiro:** É, mas eu acho que ele não, ele acho que já foi,

**CAMILA MAURA MOREIRA DA SILVA:** atrasando.

**Talita Ribeiro:** é porque eu tô no release também,

**CAMILA MAURA MOREIRA DA SILVA:** Ah,

**Talita Ribeiro:** né?

**CAMILA MAURA MOREIRA DA SILVA:** você tá em release. Já tá em produção C.

**Talita Ribeiro:** É. Eh, então aí foi também para desenvolvimento. A gente tinha feito um tempo atrás, deixa eu até ver aqui, a gente já foi duas coisas, né? A um foi de pré-atendimento, tem essa daqui, ó. a gente já tinha feito desenvolvimento a opção de edição. Então aqui e aí eu não sei se foi, então aqui a gente na verdade já tinha antes no própria tela do da da pessoa, ela consegui ir pro via para poder alterar, né?

  

### 00:10:10

**Talita Ribeiro:** Aqui no listagem do documento aqui, ela já conseguia alterar lá direto no via. Então isso já foi desenvolvido também de alterar o documento, né? Então, foi uma iso que a gente fez eh a opção de solicitação de documentos também, então que é essa do Braida. Então, a opção de solicitação de documentos é uma que vai aparecer aqui no

**CAMILA MAURA MOREIRA DA SILVA:** caso ou na pauta, onde é

**Talita Ribeiro:** vai ser no na pessoa aí. Então, a solicitação de documentos, ela é na pessoa, no prontuário. É, então no prontuário, aqui no prontuário da pessoa, então deixa eu voltar aqui. Aí a gente vai ter uma opção aqui para solicitar documentos que vai pro Braida e aí segue aquele fluxo do Brian.

**CAMILA MAURA MOREIRA DA SILVA:** Sim, sim, sim.

**Talita Ribeiro:** Então isso daqui também já foi implementado, a gente mandando os dados lá pro Braida e o Braida volta com isso pra gente quando finaliza, usando o mesmo serviço, colocando os documentos lá onde já estão. Ah, outra coisa também que já foi desenvolvido, só também para te falar do da questão do pré-atendimento, né, foi aquela questão que a gente viu que eu não, isso daqui para mim é o que tá mais nebuloso, se vai ser utilizado ou não, que eu acho que o não voltou pro Braida, não foi priorizado lá no Braida.

  

### 00:11:28

**CAMILA MAURA MOREIRA DA SILVA:** M.

**Talita Ribeiro:** que é na caixa de na pauta do dia, a gente exibir também a opção de ele ir pro Maria,

**CAMILA MAURA MOREIRA DA SILVA:** É, não,

**Talita Ribeiro:** que é aquela a gente não vão não vão fazer.

**CAMILA MAURA MOREIRA DA SILVA:** isso aí a gente não ia fazer não. Não, por que que acontece?

**Talita Ribeiro:** É porque a gente fez do lado do verde.

**CAMILA MAURA MOREIRA DA SILVA:** É, então ele ficou pronto, só que que era um botãozinho hoje.

**Talita Ribeiro:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** É esse aqui, ó. Deixa eu compartilhar também tela.

**Talita Ribeiro:** É.

**CAMILA MAURA MOREIRA DA SILVA:** É isso aqui. Que que você tava falando, né? Esse aqui é um caso. A Diusela, Diusela, Gisela,

**Talita Ribeiro:** Ahã.

**CAMILA MAURA MOREIRA DA SILVA:** Gisela, acho que é Guizela.

**Talita Ribeiro:** Eh,

**CAMILA MAURA MOREIRA DA SILVA:** É esse botãozinho aqui,

**Talita Ribeiro:** esse daí tá indo,

**CAMILA MAURA MOREIRA DA SILVA:** ó.

**Talita Ribeiro:** esse botão tá indo pro verde.

  

### 00:12:04

**CAMILA MAURA MOREIRA DA SILVA:** Isso. Esse botão vai abrir e a gente vai cair lá no noário dela e aí vai cair direto na aba de documentos anexados. Aí aqui,

**Talita Ribeiro:** É.

**CAMILA MAURA MOREIRA DA SILVA:** se ela clicar nesse botão, ela vai pro via, que na verdade tem que mudar o nome, né? Maria, entendimento. Tem que mudar o RL. Eh, aí ele cai nos documentos que já foram sincronizados. Ela consegue reabrir para solicitar já. Ah, vocês não tão vendo? Ai,

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** que pera aí.

**Talita Ribeiro:** não estamos vendo, mas

**CAMILA MAURA MOREIRA DA SILVA:** Isso, ela caiu nessa tela aqui. Quando ela clicou lá no no nesse naquele botãozinho. Aí, aqui você já consegue reabrir para solicitar. Não vou fazer que eu tô em produção. Reabrir para solicitar.

  

### 00:12:38

**Talita Ribeiro:** ah, tá.

**CAMILA MAURA MOREIRA DA SILVA:** Isso já tá disponível. Eh,

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** aí aqui eu vejo document.

**Talita Ribeiro:** mas tem aquele outro que a gente ia mostrar que ela não finalizou a entrega, mas ela tá ainda com documentos prendentes. A gente implementou isso na ISO a

**CAMILA MAURA MOREIRA DA SILVA:** Sim, sim. Você já tá já tá pronto da parte do Braider. O que acontece? A gente só não botou em produção ainda porque eu acredito que a administração não tem por lançar agora, né? Ficou pronto, tipo, semana retrasada. Ninguém vai ver, ninguém vai usar. Eu acho que pode ser uma entrega preparada pro ano que vem.

**Talita Ribeiro:** Tá. Então, só para eu entender, então, desse fluxo todo e aí só falta o que vocês visualizam que para essa

**CAMILA MAURA MOREIRA DA SILVA:** Eu

**Talita Ribeiro:** só falta realmente visualizar. Então, no caso,

  

### 00:13:20

**CAMILA MAURA MOREIRA DA SILVA:** acredito que sim. Dentro que foi pedido pra gente, só falta ter o acesso via caso, porque hoje a gente já possibilita que você visualize dentro do vídeo. Essa era a primeira opção, primeira primeira demanda. A segunda demanda, visualize um atalho no caso para facilitar. Não tem que ficar sempre indo no prontuário para gente saber que eles usam muito prontuário. Isso era a segunda. Terceira possibilidade de solicitar documentos.

**Talita Ribeiro:** então,

**CAMILA MAURA MOREIRA DA SILVA:** Essas eram as três frentes que a gente precisava de pré-atendimento. O que é possível pro ano que vem? tem muita possibilidade. Essa ferramenta é muito boa.

**Talita Ribeiro:** Mhm.

**CAMILA MAURA MOREIRA DA SILVA:** A gente pode usar ela presencialmente, aquele QR code que pode ser gerado pro assistido que está lá, que pode pode ser adiantado o atendimento dele enquanto ele tá do lado de fora esperando o defensor, aguardando, tomando o cafezinho dele, antecipando os documentos para para para quando ele sentar lá na frente do do servidor ou do defensor, ele já ter escaneado ele mesmo, já ter dado conta dos documentos que ele precisa.

  

### 00:14:19

**CAMILA MAURA MOREIRA DA SILVA:** Isso era o que tava pendente, né,

**Talita Ribeiro:** Não.

**CAMILA MAURA MOREIRA DA SILVA:** essa essa atividade dentro do presencial.

**Talita Ribeiro:** Sim, sim. Aí,

**CAMILA MAURA MOREIRA DA SILVA:** Talvez esses,

**Talita Ribeiro:** você acha que vale a pena a gente já tentar alguma coisa? eh de propor alguma coisa de desse fluxo ou deixa primeiro,

**CAMILA MAURA MOREIRA DA SILVA:** acho que vale. Eu acho que vale.

**Talita Ribeiro:** tá?

**CAMILA MAURA MOREIRA DA SILVA:** Acho que vale, porque isso já foi conversado, isso já foi aprovado. A gente só não fez porque a gente estava dependendo do como solicitar documentos e resolvendo a questão da vincul de trazer o caso, de trazer os o o a possibilidade de selecionar documentos pelo Yeah. o assunto para eh eh considerando que a pessoa já tem um caso para varas, pré-atendimento, varas, que a gente chama de pré-atendimento varas. Esse era que tava aprendendo. Então assim, da parte do brother tá pronto, eu não sei se da parte do verde como tá.

  

### 00:15:05

**Talita Ribeiro:** do verde do encaminhamento. Então eu não sei se tá do pronto do briida não. O de exibir encaminhamento. É porque lá da questão dele eu vou ter que alinhar novamente isso com ele. que a questão dele era exibir os encaminhamentos. Eu acho que ele não tá fazendo de selecionar, tem que ver se tá fazendo isso. Agora, o do verde também não teria alteração, né? Porque o envio ele vai usar o mesmo serviço, vai cair na mesma tela,

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Talita Ribeiro:** então vai ser a mesma coisa, a menos que a gente queira exibir também junto ao encaminhamento, os documentos. Aí talvez tenha que ter alguma alteração nesse sentido, entendeu? Vou ver aqui,

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Talita Ribeiro:** tá? Então, na na listagem dos encaminhamentos, exibir talvez os o o como a gente exibe lá na pauta do dia com agendamento, né,

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Talita Ribeiro:** o link pro pro para pro pros documentos anexos. Talvez seja isso, entendeu? Mas o continua caindo os documentos anexos, continua sendo.

  

### 00:15:58

**Talita Ribeiro:** E a gente tá teria que ver se ah se com o surgimento agora do encaminhamento associado do Qcode da pessoa poder pedir de outra forma, se a gente vai querer outra forma de agrupamento, se vai ficar confuso, mas eu acho que isso tem mais a ver com o uso do que a gente consiga antecipar, né?

**CAMILA MAURA MOREIRA DA SILVA:** Ó, vou, eu abri aqui em homologia, tem até um envio aqui concluído do Diogo. E vou pegar aqui, ó, novo, botar o meu mesmo. Não tá meu nome pegar o pegar aqui no ré tá aqui, hein? Ó, tan, tenho o meu acesso ao meu prontuário aqui. Eu não tenho nenhum caso no meu no órgão da Coordenadoria de Inovação. Então ele ele faz a busca assunto verde aí, enfim, escreve aqui crios contra família dano dano dano tanã. Ou aí tem como solicitar já tem os pré-selecionados obrigatórios.

**Talita Ribeiro:** Ah,

**CAMILA MAURA MOREIRA DA SILVA:** Não solicitar.

**Talita Ribeiro:** então eu já tenho caso aí o personalizado ali.

  

### 00:17:02

**CAMILA MAURA MOREIRA DA SILVA:** personalizado,

**Talita Ribeiro:** personalizada.

**CAMILA MAURA MOREIRA DA SILVA:** substituir lista. Aí eu vou lá e boto o nome do nome do assunto, sei lá, teste, qualquer coisa. Adicionar documentos, tá?

**Talita Ribeiro:** Mhm.

**CAMILA MAURA MOREIRA DA SILVA:** Eh, certidão de nascimento da do filho obrigatório ou não solicitar. Solicitar. Aí eu clico aqui e crio pedido.

**Talita Ribeiro:** Угуm.

**CAMILA MAURA MOREIRA DA SILVA:** Aí eu tô criando pedido,

**Talita Ribeiro:** Угу.

**CAMILA MAURA MOREIRA DA SILVA:** gerei o Qcode. Aí já vem uma mensagem pré-pronta que você pode editar. Se você clicar aqui,

**Talita Ribeiro:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** você abre no seu WhatsApp, não no WhatsApp da Maria. Isso é uma,

**Talita Ribeiro:** Ah,

**CAMILA MAURA MOREIRA DA SILVA:** isso é uma questãozinha.

**Talita Ribeiro:** sim.

**CAMILA MAURA MOREIRA DA SILVA:** V se eu clicar aqui, vai pro meu que, né,

**Talita Ribeiro:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** tem que abrir pela Maria.

  

### 00:17:45

**CAMILA MAURA MOREIRA DA SILVA:** Eh, porque por enquanto a gente faz por aqui, mas a ideia é que próximo passo é que seja feito pela Maria.

**Talita Ribeiro:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** você porque us h vários usam,

**Talita Ribeiro:** Yeah.

**CAMILA MAURA MOREIRA DA SILVA:** mas várias usam os próprios eh zaps delas. Aí você copia a mensagem ou só o link. Você pode copiar mensagem, editar mensagem, copiar mensagem ou apresentar esse QR code lá na hora pro assistido.

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** Aí eu posso criar outro ou ver o pré-atendimento.

**Talita Ribeiro:** e eu Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** Nesse caso eu não tenho nada, então tá aqui, ó.

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** Consigo compartilhar.

**Talita Ribeiro:** daquele fluxo que a gente tinha pensado completo de todas as falas do pré-atendimento, acho que falta, quer dizer, faltam algum, a gente pode rever, mas falta, por exemplo, esse que você falou, é o do QRCE presencial, a gente tentar antecipar algum agendamento que ele ainda não recebeu o link, ou um agendamento ou um atendimento da hora e enviar os documentos padrão, que eu acho que a gente tinha despriorizado isso e a questão dos encaminhamentos também que podem estar associados a alguns documentos.

  

### 00:18:39

**CAMILA MAURA MOREIRA DA SILVA:** Aha.

**Talita Ribeiro:** Mas eu tendo achar que o fato da gente ter agora essa solicitação de documentos vai meio que engolir essas outras fases,

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Talita Ribeiro:** mas a gente pode eh eu vou vou pelo menos ver como é que vai ficar essa questão do do encaminhamento e das outras fases pra gente trazer e discutir na próxima reunião, tá bem?

**CAMILA MAURA MOREIRA DA SILVA:** Mano, dá para fazer bastante coisa, enfim. Tá,

**Talita Ribeiro:** Aham.

**CAMILA MAURA MOREIRA DA SILVA:** eu considero que está tem muita muito potencial aqui, tá completo, tem todo o fluxo aqui.

**Talita Ribeiro:** Ah.

**CAMILA MAURA MOREIRA DA SILVA:** A gente só precisa eh bater o martelo se como a gente vai liberar isso, como a gente vai comunicar isso, se bater, testar o fluxo real assim numa vara antes de lançar isso para eh pro público em geral, né? Tem que comunicar, tem que fazer treinamentos, enfim.

**Talita Ribeiro:** Eh,

**CAMILA MAURA MOREIRA DA SILVA:** Mas considero que tá atende de bem,

**Talita Ribeiro:** acho deixa.

  

### 00:19:27

**CAMILA MAURA MOREIRA DA SILVA:** tá?

**Talita Ribeiro:** Tá,

**CAMILA MAURA MOREIRA DA SILVA:** Já já tem bastante coisa já atende bem.

**Talita Ribeiro:** tá. Outro ponto,

**CAMILA MAURA MOREIRA DA SILVA:** Угуm.

**Talita Ribeiro:** e aí aproveitando que você tava até no próprio Maria, outro ponto que eu ia comentar era sobre a questão da própria responsividade para eu dar algum tipo de feedback também paraa nossa equipe de PX, né? Assim, ontem na apresentação da tela, eh, eu fiquei pensando se vocês e o quanto isso

**CAMILA MAURA MOREIRA DA SILVA:** Угуm.

**Talita Ribeiro:** pode ser problemático, né? Aqui, aqui no Braida, ele tem momentos em que ocupa toda a tela e outros momentos que não ocupa. Por exemplo, do pré-atendimento não tava ocupando toda a tela, né? Tinha aqueles espaços em branco nas laterais. Ter eh o que que eu entendo,

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Talita Ribeiro:** e aí eu queria ter essa percepção de vocês, é que para cadastro, para cadastro de coisas assim, ah, escrita de textos, ocupar toda a tela, principalmente se ela for muito grande, pode ser desconfortável. Mas eu não sei se vocês têm essa.

  

### 00:20:27

**Talita Ribeiro:** Então, a gente tem a necessidade até de dar, quando eu tô, por exemplo, no Zoom, no Google Docs, e aí se tá ocupando toda a tela, eu fico desconfortável olhando para toda a minha tela com o editor aberto, né, de ponto a ponto.

**CAMILA MAURA MOREIRA DA SILVA:** M.

**Talita Ribeiro:** Então, a gente tem que ter a necessidade aqui do nosso daquela parte branca. Eh, o que que vocês têm percebido com o uso do Mari em relação a isso? Porque o marido ele tem partes que são assim, tem partes que eu acho que são todos, principalmente quando ele mostra a perspectiva do da geração do documento e do da parte lá do resumo, né? se você quiser mostrar,

**CAMILA MAURA MOREIRA DA SILVA:** Vou fazer isso agora.

**Talita Ribeiro:** porque eu tô com medo e aí assim,

**CAMILA MAURA MOREIRA DA SILVA:** Você foi falando, hein?

**Talita Ribeiro:** só porque eu tô eu tô com medo só de E é uma questão que eu queria que vocês eh trouxessem também quando a gente fizesse a apresentação de alguma dessas telas vocês ainda quererem que eu passe toda a tela e a gente tá colocando espaço em branco e aí depois a gente tem que voltar com isso.

  

### 00:21:19

**Talita Ribeiro:** Eu não quero voltar nas telas que a gente já tá propondo. Por exemplo, aqui a gente tem esse espaço aqui em brão, né, na lateral direita esquerda, né,

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Talita Ribeiro:** que eu acho que é meio que traz o um certo conforto, né? É,

**CAMILA MAURA MOREIRA DA SILVA:** Deixa eu abrir aqui um digital. Então você perguntou como tem sido usado. Eh,

**Talita Ribeiro:** o pessoal tá gostando,

**CAMILA MAURA MOREIRA DA SILVA:** o pessoal não tem reclamação,

**Talita Ribeiro:** tá tendo uma boa experiência.

**CAMILA MAURA MOREIRA DA SILVA:** eles estão gostando. Fato é, eles tem momentos que ele aproveita toda a tela. Vou mostrar um deles. Eh, inclusive as pessoas têm usado assim,

**Talita Ribeiro:** menor pelo costume com verde.

**CAMILA MAURA MOREIRA DA SILVA:** menor. Eu tenho visto, eh, eu não sei por, mas eu vejo muita gente com quando tá com ele aberto tá assim. Eu sou assim.

  

### 00:22:04

**CAMILA MAURA MOREIRA DA SILVA:** Para mim é assim, mas esse modo aqui, quando você entra num atendimento, ó, como é que ele faz?

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** Ele abre,

**Talita Ribeiro:** ele ocupa tudo.

**CAMILA MAURA MOREIRA DA SILVA:** ele ocupa tudo. E não só aqui, quanto aqui também ele ocupa tudo. Então, tem momentos que ele ocupa tudo e tem momentos que ele faz uma tela mais aberta. Não temos reclamações, né? mesmo ele tendo esse comportamento diferente nas telas, não temos não temos reclamações e as responsividades tem funcionado. Então, até agora ninguém reclamou sobre isso aí, não.

**Talita Ribeiro:** Tá.

**CAMILA MAURA MOREIRA DA SILVA:** Tá funcionando dessa forma,

**Talita Ribeiro:** Então, então, então a gente não tá com a perspectiva de tudo ser ocupado, ocupar toda a tela, né? Então a gente não tá,

**CAMILA MAURA MOREIRA DA SILVA:** então.

**Talita Ribeiro:** não tá, é porque assim, uma, eu sei que além da questão do mobile, a gente sabe que tem gente que usa aquelas telas grandes, gigantes, aí eu não sei se a pessoa iria ficar desconfortável em ter uma coisa miolo.

  

### 00:22:52

**CAMILA MAURA MOREIRA DA SILVA:** Sim, eu sou cega,

**Talita Ribeiro:** Aí eu só queria,

**CAMILA MAURA MOREIRA DA SILVA:** então para mim é desse tamanhão.

**Talita Ribeiro:** tá? Não, tranquilo.

**CAMILA MAURA MOREIRA DA SILVA:** Mas assim,

**Talita Ribeiro:** Então,

**CAMILA MAURA MOREIRA DA SILVA:** a galera tem feito isso aqui, eu fico louca. Eu falei: "Caraca, eu não me incomoda, cara, muito pequenininho." Mas aí eles falam:

**Talita Ribeiro:** não,

**CAMILA MAURA MOREIRA DA SILVA:** "Ah, porque eu vejo".

**Talita Ribeiro:** assim também me coma.

**CAMILA MAURA MOREIRA DA SILVA:** É porque você foca e vê tudo num único lugar melhor quando você faz isso aqui, você procura na tela. Você olha, olha para cá, você olha para cá, você olha para cá, você olha para cá. Assim não, assim você consegue ver tudo mais rápido. Essa é a explicação que eu recebo.

**Talita Ribeiro:** Ah,

**CAMILA MAURA MOREIRA DA SILVA:** No.

**Talita Ribeiro:** é. Tá. O meu último ponto seria relação a desmembramento e unificação. E aí eu acho que tem mais a ver com Yann e Diogo, né?

  

### 00:23:34

**Talita Ribeiro:** a gente eh fez um assim, o Rafael veio falar comigo, ã, que a gente teve aquelas demandas de fazer o desmembramento, né, que teve que ser feito via, eh, eh, banco, o do de três Yeah. Rios, eh, vocês acham que vale a pena a gente discutir as regras para alterar a funcionalidade? Que assim, eu a gente discuti, a gente já fez, a gente fez uma funcionalidade já que altera a questão da intimação e do tipo de assistido de caso. Então, a gente tem, a gente tem isso pontuado. Vocês acham que tem mais alguma regra? Vocês acham que vale a pena a gente priorizar para alguma sprint isso? tanto do Rafael quanto do eh, só para eu saber o quanto eu teria que alterar ela mais, porque depois que eu primeiro criei ela eh fazendo eh alterando o desmembramento da tela para considerar o tipo de assistido de caso também como o item a ser utilizado na hora do desmembramento. depois surgir a alteração pra gente colocar a a intimação e um período de recebimento de intimações para ser migrado também para determinada eh para determinado órgão.

  

### 00:24:50

**Talita Ribeiro:** Além desses dois pontos, tem mais alguma coisa que a gente queria colocar dentro do contexto e isso vai ser priorizado ou eh não vale a pena a gente mexer nisso agora?

**Yann Naylor Francisco:** Então, Talita, eu acho que por enquanto eh esses dois quesitos que foram eh fatores importantes que impediram a gente de dar prosseguimento diretamente pela ferramenta, mas eu acho que deveria ser feita uma revisão no sentido de do próprio desmembramento e o que foi descrito na ISO, eh, o que faltou, entendeu? que não tá nessa relação, que não existe no na ferramenta diretamente lá no no frontend,

**Talita Ribeiro:** Mas você falando em relação ao que foi feito,

**Yann Naylor Francisco:** entendeu?

**Talita Ribeiro:** porque o que foi feito agora foi a questão das intimações que não tinha como mesmo.

**Yann Naylor Francisco:** É,

**Talita Ribeiro:** Faltou,

**Yann Naylor Francisco:** então e é que foi foram várias coisas,

**Talita Ribeiro:** faltou pessoa e foram outras coisas,

**Yann Naylor Francisco:** foram várias coisas, né?

**Talita Ribeiro:** mas

**Yann Naylor Francisco:** Eh, foram foram vários vários procedimentos. Três rios demorou bastante. Três rios é um caso complexo,

  

### 00:25:59

**Talita Ribeiro:** M.

**Yann Naylor Francisco:** tá voltando agora para fazer outra coisa que que foi decidida no conselho. Então assim, a priori o esses dois quesitos que já foram pontuados, isso já trariam uma tranquilidade paraa gente, mas sim, haverão outras outras melhorias na ferramenta, mas por enquanto essas duas já valem, já são bem importantes.

**Talita Ribeiro:** Tá beleza. É porque os outros pontos, o Rafael até eh me falou que eram questões muito, foi Rafael e o Bezerra, né, que falaram que eram questões muito específicas de Transriso. Eu não fiquei não não não sentia a necessidade de trazer pra tela também. Eu não sei se vocês veem isso diferente,

**Yann Naylor Francisco:** É, não, eu teria que avaliar ponto a ponto,

**Talita Ribeiro:** mas eu Угу.

**Yann Naylor Francisco:** basicamente. Yeah. Mas assim, eu acredito que a gente pode entregar da forma com essas duas que foram pontuadas. Acho que a gente pode entregar a ferramenta da forma que tá, que já vai atender um escopo maior de casos e sempre vai haver uma situação ou outra de exceção.

  

### 00:27:10

**Yann Naylor Francisco:** E aí a gente vê como é que lida. Eu sei que impedir a gente não vai poder impedir. Eu entendo que já foi comentado isso há um tempo atrás. Ah, não. Eh, seria ideal que só fizesse pela ferramenta e não não fizesse de outra forma. Eu sei, o ideal é esse, mas tem coisas que fogem da nossa alçada e tem que ser feito de de imediato, entendeu? M.

**Talita Ribeiro:** Não, show de bom. Só para alinhar, professor, não tô esquecendo alguma coisa, teria que colocar lá. E e assim, vai tá na tá no nosso backlog. E aí, o meu último ponto antes de passar paraa Thaiana é só falar que a gente tem que dar uma, acho que a gente vai ter que ter uma reunião para limpar esse backlog, porque assim, eh, cada vez mais eu, o que que eu tava falando que eu tava com medo com Thaiana, foi uma coisa assim que eu consegui fazer um controle melhor lá no backlog do de rotinas, né, do do ainda com alguns pontos que a gente não eh que que acho que valeria a pena a gente priorizar e tal, porque olha só, eh, a gente tá com isso só para, eh, o módulo verde geral, né?

  

### 00:28:25

**Talita Ribeiro:** A gente tem aqui todas essas issos e tem coisas pontuadas e a gente perdeu já a noção do que aqui é prioritário. Eu sei que a gente tá com foco no nos projetos, tá? Eu sei que a gente tá com foco nos projetos. Eh, mas eu não sei se isso é o fato, é, é, é simplesmente já é suficiente pra gente dizer que a gente pode omitir todo o resto. E aí, ao mesmo tempo, numa reunião de abertura de sprint, a gente não tem como ficar falando sobre, olha, tem esse item, tem esse item. Então não tem como na reunir, a gente tá com, pelo menos eu tenho sentido essa dificuldade, Thaiana, provavelmente também de a gente tentar criar um direcionamento um pouquinho melhor para vocês sobre as opções das tentado seguir sempre o o os projetos de vocês prioritários, mas sempre tem algum ponto aqui que a gente não sabe se é prioritário, se e não tem como na reunião a gente pegar, passar item por item, porque tem para cada aba dessa, a gente tem n coisas omitidas, coisas que eh, né, a gente sabe que tutela, a gente sabe grandes projetos, a gente tá tranquilo, né, mas tem outras que acho que vale a pena a gente ter uma reunião, estou falando de vocês, eh, eh, a minha opinião, tá?

  

### 00:29:48

**Talita Ribeiro:** Vale a pena a gente ter uma reunião para li. Olha isso daqui. Descancelou, despriorizou. Não, continua. continua pertinente, mas é pertinente pra gente trazer numa próxima sprint para não trazer, porque, por exemplo, essa questão do desmembramento virou uma iso aqui perdida. Aí eu não sei se eu trago como opção, se eu não trago numa própria numa próxima abertura, né? a gente tá trazendo as coisas, eu vou sempre trazer como opção pré-atendimento, vou sempre trazer como opção STF, vou sempre trazer como opção, mas aí acaba que todo o resto que um dia foi visto como prioritário ficou no backlog e eu não sei se é mais prioritário, se vai apagar o incêndio ou não. E aí acaba criando muito ruído aqui no nosso backlog. Então assim, não é um problema não é um problema grande porque a gente a gente tá tratando da questão dos projetos prioritários, tá? Mas é só para avisar vocês que as demandas que vocês estão passando pra gente tá ficando aqui. A gente, só que a gente tá perdendo o controle de trazer isso para vocês na sprint, porque parece que tudo deixou de ser prioridade.

  

### 00:30:54

**Talita Ribeiro:** A gente não sabe se isso é verdade. Então,

**CAMILA MAURA MOREIRA DA SILVA:** Eh, respondendo rapidinho na sua colocação, Tita, a gente 2025 ele foi marcado por eh muitas issas de melhoria. Isso foi um alvo de um alvo de crítica muito grande pelo Dr. Anderson, porque eh eram muitas melhorias que resolviam gargalos, que melhoravam a experiência, mas elas eram isoladas, então a gente eh tinha dificuldade de comunicar bem essas melhorias, então acaba perdendo um pouco o senso de valor que a gente tava entregando. Não tinha tanta visibilidade. E aí a gente fez uma mudança de 20 meados de 25 para 26 pra gente se orientar a projetos, porque aí a gente consegue comunicar melhor aquilo que a gente tá entregando e a gente focaliza o esforço em grandes projetos, em grandes entregas e dá essa percepção de valor e comunica-se eh melhor, né, e organiza, né, focando fica mais mais fácil. Eh, e isso deu muito resultado pra gente. A gente viu, né, ao longo do ano 2026, um ano super premiado.

  

### 00:31:58

**CAMILA MAURA MOREIRA DA SILVA:** Eh, eu entendo que tem muito backlog ali, que tem muita coisa interessante a ser tratada, melhorias. Entendo que a gente vai continuar com o com o foco e o fôlego nas prioridades que essa gestão é a forma como essa gestão trabalha. Então, eh, foco nas nos projetos, é o que eles querem ter, eles querem entregáveis. Então, um botão ou um comportamento diferente ou alguma coisa assim menor que atinge todo mundo, mas não tem esse grande impacto, não é uma coisa que eles têm eh priorizado. Acho que a gente pode olhar e fazer um exercício de de repente complementa uma sprint com isso. às vezes aconteceu inclusive, né, acho que foi foi ontem a gente colocou algumas coisinhas de CRC, vai complementando com melhorias, eh, sempre focando nos nas prioridades, porque no final das contas é o que a gente senta toda cada 15 dias comor Paul ele cobra as prioridades como estão evoluindo. Então, se a a gente voltar a essa lógica de olhar pro pro backlog e fazer as melhorias e enfimar com mais melhorias, a gente perde um pouco de espaço pros projetos.

  

### 00:33:03

**CAMILA MAURA MOREIRA DA SILVA:** Então, eu diria que eh de repente a gente pode pensar numa sprint mais focada, uma sprint de melhoria e uma sprint de projeto, talvez, mas eu acho que a gente teria que olhar os primeiro o backlog. Aí a gente senta, olha o backlog e fala do que que dá para aproveitar aqui que não, o que que realmente perdeu prioridade, porque muita coisa mudou,

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** muita coisa deixou de fazer sentido também.

**Talita Ribeiro:** talvez assim nem tirar assim, ah, não, isso daí perdeu a prioridade, assim, é importante também quando tudo uma coisa saiu totalmente da prioridade, mas pelo menos elencar aquilo, cara, isso é muito importante, a gente esqueceu. Eu acho que esse é o,

**CAMILA MAURA MOREIRA DA SILVA:** Sim.

**Talita Ribeiro:** eu acho que esse daí é o meu maior medo. É só a gente tá perdendo uma coisa que já era para ter sido implementada e a gente esqueceu porque foi projeto prioritário passando em cima do projeto prioritário, foi demanda urgente passando em cima e a gente esqueceu aquilo que era super urgente e não tava na nossa cabeça,

  

### 00:33:48

**CAMILA MAURA MOREIRA DA SILVA:** Ага.

**Talita Ribeiro:** né, Thaiana? Yeah.

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** Não, sóentando, pra gente fazer, como a gente vem fazendo essa questão de o máximo da sprintar projeto e a gente complementa com melhorias, a gente precisa saber quais são as melhorias prioritárias, porque ela tem que chegar pontuada na sprint para você poder escolher, né? A tô tando assim durante as as quartas, vocês durante as quartas acabam pedindo, né, questões pontuais, melhorias e às vezes eu priorizo essas porque são mais recentes e tal, mas ficou alguma coisa para trás, não sei. Eu tenho que pontuar qual o melhor eu tenho que pontuar para chegar disponível para você. Talvez essa também seja uma questão não de aumentar a pontuação das sprint de melhoria, mas saber o que que eu tenho que que deixar disponível, né? M.

**CAMILA MAURA MOREIRA DA SILVA:** É isso sim. Super Nintendo.

**Talita Ribeiro:** É, é,

**CAMILA MAURA MOREIRA DA SILVA:** Super Nintendo.

**Talita Ribeiro:** é isso. Então assim, vale a pena, talvez essa reunião eh que a gente vai ter, não sei se na próxima semana a gente faz isso meio uma coisa mais de light, né?

  

### 00:34:45

**Talita Ribeiro:** Doutor, não sei se vai tá, então a gente pode tentar fazer alguma coisa nesse sentido, uma coisa mais light, talvez já trazer alguma coisa também daquela do que você pediu do do e-mail da prioritário, assim sobre o que que tá faltando pra gente fechar esse ano com olha, tem que destravar isso, isso, isso, isso.

**CAMILA MAURA MOREIRA DA SILVA:** M.

**Talita Ribeiro:** Eu me comprometo a trazer isso na próxima reunião também. Eh, e a gente tem esse mente, tá? E aí,

**CAMILA MAURA MOREIRA DA SILVA:** Perfeito.

**Talita Ribeiro:** agora eu vou passar pra Thaiana. Meus pontos eram esses.

**CAMILA MAURA MOREIRA DA SILVA:** Tá ótimo. Ть.

**Thaiana Lima:** Beleza. Deixa eu só compartilhar com pessoas aí. Não sei se essa pergunta que vou fazer agora professora do Anderson, mas você já talvez tem uma noção? de passar para ele. A gente entrou na sprint com o registro de alertas, eh, a expansão, né, dos alertas que do prontuário. E nessa revisão que a gente fez, a gente removeu o alerta de negativa de gratuidade, porque ele seria suficiente, eh, pela ausência de pficiência, só que com negativa de gratuidade era o alerta que tá em produção.

  

### 00:35:59

**Thaiana Lima:** Então a gente tem dados em produção com esse alerta. Na hora que a gente subir isso aqui, eu não vou poder colocar de novas novas pessoas esse alerta. A minha pergunta é se a gente permanece com quem já tá com negativa de erotidade assim e esse é um tipo diferente, ele é oculto para novos usos ou se a gente resolve esse passivo trocando para a ausência de hipossuficiência.

**CAMILA MAURA MOREIRA DA SILVA:** Hum. Negativa de gratuidade é quase um sinônimo de ausência de hipossuficiência, não é mesmo? Eu acho que inclusive é um termo mais suave, ausência de suficiência do que negativa de de de gratuidade. Se não for um esforço muito grande, eu acho que trocar negativa de gratuidade por ausência de por suficiência, já que eles são sinônimos, faz sentido. Senão você vai ter um num lado, depois vai vai ter terminologias diferentes.

**Diogo Leite Mesquita:** Mas a a sua dúvida a sua dúvida era só sobre a termologia mesmo, Thaiana?

**Thaiana Lima:** Não. Eh, o que tá em produção hoje tá ligado com o tipo negativa de criatuidade.

  

### 00:37:09

**Thaiana Lima:** Se a gente tivesse que manter todo mundo tá em produção com esse tipo, a gente tinha que fazer uma diferença aqui para ele não ser exibido nos novos alertas.

**CAMILA MAURA MOREIRA DA SILVA:** É porque eu tô entendendo que o a ausência de hipossuficiência substitui, porque é um termo muito próximo de negativa de gratuidade. Você tem negativa de gratuidade por condição de hipossuficiência.

**Thaiana Lima:** Então são equivalentes mesmo, a gente a gente tem que só fazer esse ajuste. Quando você entrar em produção, todo mundo que tá com negativa de gratuidade vai passar, na verdade ser ausência de suficiência. Visualmente eles vão enxergar a diferença.

**Diogo Leite Mesquita:** É, mas aí tira, você tá falando assim, tira a funcionalidade antiga e deixa só essa, não é isso?

**Thaiana Lima:** Ela já vai ter que se alterar de qualquer forma porque ela era um alerta único. Aqui é múltipla.

**Diogo Leite Mesquita:** Tudo bem. Eu acho que perfeito. Acho que o entendimento é esse. Eu acho que só bate depois a gente bate essa esse entendimento se realmente são coisas distintas.

  

### 00:38:07

**Diogo Leite Mesquita:** Eu sei que tem casos bem específicos que a pessoa pode ter dinheiro, mas tem a negativa de de atuidade, né? A pessoa tá de madrugada, tem é rica, mas não tem dinheiro, não tem como pegar um advogado e aí ela não é suficiente e tem e tem o atendimento às vezes estrangeiro também. Então tem casos bem específicos que não bate, mas aí eu acho que Só do Ron.

**CAMILA MAURA MOREIRA DA SILVA:** Aí eu acho que é inviabilidade jurídica que é super amplo, mas é OK. a gente pode bater, a gente pode bater com Anderson, porque eu eu entendo que tudo isso cabe em viabilidade jurídica e é um termo tão amplo que às vezes a pessoa Mas a inviabilidade jurídica é o que exatamente? Eh, mas sim, a gente pode ter essa Esse batimento aí com Anderson.

**Diogo Leite Mesquita:** Acho que ele ele ele já falou, ele chegou a a definir esses campos aí, Thaiana, numa das reuniões ou própria doutora Fátima, não lembro.

**Thaiana Lima:** Não, isso. A lista inicial veio da Dra. Fátima, mas a gente validou com o Dr. Anderson.

  

### 00:39:07

**Diogo Leite Mesquita:** Validou com ele, né? Tá, então perfeito.

**Thaiana Lima:** Oi.

**CAMILA MAURA MOREIRA DA SILVA:** Ah, é.

**Thaiana Lima:** Então, beleza.

**CAMILA MAURA MOREIRA DA SILVA:** E quando quando você coloca a inviabilidade jurídica, por exemplo, você coloca algum nível de justificativa? Quando coloca só aparece tem,

**Thaiana Lima:** Tem não tem a justificativa e tem também caso,

**CAMILA MAURA MOREIRA DA SILVA:** né? Tá show.

**Thaiana Lima:** que é outra alteração que não tinha antes. Se a gente trocar quem tá hoje com negativa para a inviabilidade jurídica, o alerta vai ficar meio que pela metade, porque eu não tô dizendo qual caso relacionado.

**CAMILA MAURA MOREIRA DA SILVA:** Ah.

**Thaiana Lima:** Acho que o pacificência é o que tem menor impacto mesmo. Vou mostrar para vocês a gente já tem sobre a alteração da do cadastro de pessoa física eh relacionado com a responsividade, que é junto da pauta do dia, é o início do próximo das próximas sprints de responsividade, né? Eu acho que a gente terminou caixa de intimação, eh, incluindo nessa sprint agora.

  

### 00:40:05

**Thaiana Lima:** E aí, já pegar um retorno com vocês. Eh, vamos lá. Eu eu fiz aqui os protótipos, eles eles não estão navegáveis, então eu vou ter que passar aqui com um zoom com vocês para poder trocar de tela. Mas vamos ver aqui se esse espaço você quando ficar toda hora eh dando play aqui. Então a gente tem a busca de pessoa. Deixa eu botar aqui do começo porque todo toda inclusão de pessoa passa por uma busca, né? Hoje é padrão do verde. Eh, ela tem os mesmos campos aqui, tá? Tá um pouquinho com a distribuição um pouquinho diferente. Antes tinha um campo por linha, né? E aí quando você busca a pessoa, tem aqui o resultado, os mesmos campos, tudo certo. Quando você diz que não é nenhuma, não é nenhum resultado e vai cadastrar uma nova pessoa, a gente já tem uma primeira pergunta aqui, né? Qual CPF ou CNPJ? e tem a possibilidade de não possuir CPF ou CPJ. E eu vou cadastrar na mão essa essa pessoa aqui no inclui pessoa.

  

### 00:41:29

**Thaiana Lima:** Ele tem menos abas, né, que visualizar porque a gente não cadastra todas aquelas informações na inclusão. A gente tem os dados pessoais aí, mantendo a questão da da receita aqui, tá? Lá tava pesquisar na receita, eles eh sugeriram trocar para verificar na receita, tá? O nome do botão, os mesmos campinhos, normal. É, nome, né, tudo mais. A gente tá colocando o padrão aqui do asterisco vermelho em campos obrigatórios, que algumas telas não tinham, você tinha que salvar para depois saber se era obrigatório e não. Tão tentando fazer isso em todas as todas as telas como padrão, tá? Ah, aqui embaixo tudo acho que não muda muita coisa. Esses campos a gente já tentou arrumar melhor um do lado do outro, que eles são bem relacionados e a forma de exibir o alerta ficou aqui no no azulzinho que tá um pouquinho diferente. Dados complementares a gente já fez, representante legal, esquema de tabelinha, os anexos estão no esquema de cardzinhos com as opções que já tem hoje, com os dados básicos. Aí já passar aqui pelo dados de contato.

  

### 00:42:43

**Thaiana Lima:** Aqui tem só alguns a a identificação da receita, né? Tem aquele chequezinho verificado com a receita bloqueado. Se a pessoa clica no lápis, as regras são são as mesmas. No de contato, a gente tem o sigilo, né, no topo, a opção do e-mail principal e o secundário que é múltiplo, o telefone se tem ou não, se possui o WhatsApp ou não, eh todos os os dados que a gente já tem hoje, endereço também tá aqui e o campo de cadastro ou tabela de de endereço aqui embaixo. Perfil socioeconômico também não teve muita alteração, mas eh são os mesmos campos, só um pouquinho a disposição um pouquinho diferente aqui. Aí a gente tem uma pergunta da gente depois pegar o feedback geral de vocês, né? Sobre as edições. Alguns lugares hoje no verde, deixa eu entrar no meu cadastro aqui, a gente tem edições que abrem eh que preenchem o campo na mesma tela. Então na hora eu vou abrir aqui o telefone para vocês visualizarem entrar no editar, mas só para ficar mais fácil a gente tá falando ainda do incluir, tá?

  

### 00:44:07

**Thaiana Lima:** No dado de contato, se eu for colocar um telefone aqui, eu já preencho os campos na tela e se eu for editar ele vai fazer esse comportamento de preencher aqui embaixo em cima. E aí eu clico no editar no endereço, acho que é a mesma coisa. No representante legal já não é. Quer dizer, é porque ele tem que cadastrar aqui em cima, né? Mas ele muda um pouquinho a situação. A sugestão de design é que a gente não faça mais esse comportamento de preencher a o formulário aqui em cima da inclusão. A gente teria um slider. Então, deixa eu voltar aqui. Quando eu clicasse lá no representante legal, por exemplo, eu abriia aqui o slider com os campos de representante legal. Se eu clicar no telefone, eu abro o slider com os dados do telefone, a mesma coisa do endereço que vai ser editado, tá? Seguindo, tentando seguir um padrão em todos os campos que tenham essa inclusão e edição, que é uma alteração do que tem hoje, né? Chama atenção porque a gente não faz isso e ele é assim desde que foi criado, né?

  

### 00:45:13

**Thaiana Lima:** Acho que eu vejo foi criado. Eu sempre tenho esse comportamento aqui preencher aqui em cima e o botão muda de incluir para editar o nome, né, do botão aqui. Vocês vem problema nisso? A gente pode seguir com padrão assim.

**CAMILA MAURA MOREIRA DA SILVA:** sem problemas. Eh, a quando abrir o slider, você, eu tô ali na página, eu quero eh editar ou incluir,

**Thaiana Lima:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** sei lá, vai abrir o slider, eu começo a preencher. Se eu fechar, eh, eh, se eu fechar, ele perde tudo aquilo que eu tava fazendo, correto? ele não salva aquela informação.

**Thaiana Lima:** Ele pede a ideia não.

**CAMILA MAURA MOREIRA DA SILVA:** Então eu botei só o telefone, aí eu sem querer cliquei, sei lá, eu quero, eu quero olhar o voltar no verde para ver outra coisa.

**Thaiana Lima:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** Então eu preciso, enfim, a minha ideia é minha, minha dúvida é se eu fechei qualquer, se eu fechei esse slider sem salvar, eu perco as informações que eu estava pré-preenchendo, correto?

  

### 00:46:11

**Thaiana Lima:** perde, mas a gente pode colocar uma confirmação como a gente faz em outros lugares. Olha, tem dados não salvos.

**CAMILA MAURA MOREIRA DA SILVA:** É, não, não, acho que não precisa botar uma confirmação. Acho que é um comportamento esperado. OK, tá bom. Tá bom.

**Thaiana Lima:** Ele ter que clicar no salvar aqui.

**CAMILA MAURA MOREIRA DA SILVA:** Não, só uma dúvida.

**Thaiana Lima:** Fica aqui embaixo.

**CAMILA MAURA MOREIRA DA SILVA:** Eh, tá. Esse salva você eh eh aí aí se quiser editar,

**Talita Ribeiro:** M.

**CAMILA MAURA MOREIRA DA SILVA:** volta lá editar e aí abre o slider de novo.

**Thaiana Lima:** Isso.

**CAMILA MAURA MOREIRA DA SILVA:** Continua.

**Thaiana Lima:** É. Salvar e salva as informações e fecha o slider. O fechar só fecha sem salvar nenhuma alteração.

**CAMILA MAURA MOREIRA DA SILVA:** Então, quiser fechar o slider, salva antes de fechar. OK, tá bom?

**Talita Ribeiro:** Thaiana,

**Thaiana Lima:** Talita.

**Talita Ribeiro:** esse comportamento de edição vai ser só quando há esse comportamento de mudar na própria tela, né?

  

### 00:46:55

**Talita Ribeiro:** Ou não?

**Thaiana Lima:** Aí já não sei quando tem o modal,

**Talita Ribeiro:** Ou é para toda e qualquer edição?

**Thaiana Lima:** quando já tem o modal, talvez faça sentido fazer isso também,

**Talita Ribeiro:** É, né?

**Thaiana Lima:** trocar o modal pelo slider.

**Talita Ribeiro:** Agora, agora, por exemplo, em quando direciona para uma nova tela, permanece na outra tela, né?

**Thaiana Lima:** É isso. Quanto a nova tela, a gente até então não chegou nessa situação,

**Talita Ribeiro:** Nova tela.

**Thaiana Lima:** mas dependendo do da complexidade da tela, ficaria na nova tela.

**Talita Ribeiro:** É porque eu fiquei pensando agora na gestão de avisos que lá tem uma edição também, né?

**Thaiana Lima:** Tem, mas ela edita o, ele não edita partes, né? Aqui eu tô editando um campo lá.

**Talita Ribeiro:** É isso que eu queria.

**Thaiana Lima:** Já tô editando tudo,

**Talita Ribeiro:** É, não tudo.

**Thaiana Lima:** o aviso inteiro.

**Talita Ribeiro:** É, é, é nesse sentido. Eu acho que a questão do slide é quando eu tô do slider é quando eu tô eh fazendo edição pontual de algum de alguma parte.

**CAMILA MAURA MOREIRA DA SILVA:** algum item que está ali na tela.

  

### 00:47:48

**Talita Ribeiro:** É,

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Thaiana Lima:** Isso.

**Talita Ribeiro:** aí eu acho que o comportamento de edição total continua numa Tela completa.

**CAMILA MAURA MOREIRA DA SILVA:** Uhum. Yeah.

**Thaiana Lima:** É que isso aqui, por exemplo, se eu tiver uma pessoa e clicar em editar a pessoa, vai pra tela de editar pessoa. Agora se eu quiser editar o endereço aqui dentro, aí eu abro o slider porque é um complemento dessa tela, né?

**CAMILA MAURA MOREIRA DA SILVA:** Beleza. Sim, faz sentido.

**Thaiana Lima:** A outra, a outra questão é, deixa eu ver se eu acho edição aqui, como não tá com link aqui, edição, edição de pessoa, pessoa física. A gente tá considerando ainda pessoa física, tá? Ah, tem o alerta da receita. Quando a gente encontra dados da receita diferente do que já estavam preenchidos aqui, a gente avisa, né, quais são os campos lá. Acho que aqui tá até mais organizado e a pessoa tem a opção de edital, rejeitar em bloca tudo ou nada. Já é assim.

  

### 00:48:54

**Thaiana Lima:** Na edição de pessoa, a gente tem a parte de cima que não existe lá na inclusão. Então, mesma coisa que a gente vai depois de aproveitar pro prontuário, né, porque é uma é algo em comum. Eh, mas aqui a gente tem, a gente não tem menu, mas tem aqui a fotinha, você consegue pelo menos ver e alterar aqui a foto da pessoa, os os dados de cabeçalho e aparecem alguns outros algumas outras opções que não tem na inclusão, tá? Então essa aqui é a parte da prioridade, né, que não foi para produção ainda.

**CAMILA MAURA MOREIRA DA SILVA:** Mhm.

**Thaiana Lima:** Tem que depois a gente eh coordenar que que vai subir primeiro, porque se subir, se não subir a parte de prioridade, a gente precisa remover essas esses avisos aqui. A situação do Eco também teve uma alteração. Eh, a sugestão é que seja nesse deck que parece uma etiqueta de mais simplificado. Aqui tá uma frase inteira, usuário com identidade verificada e a gente possa ter eh algo mais direto, identidade pendente, identidade verificada, algo mais simples, tá?

  

### 00:50:05

**Thaiana Lima:** Passar aqui pelos outros que a gente ainda não viu. A edição acho que não tem muita variação lá do que a gente já conversou do incluso o aplicativo hoje, tá bom? Entrar no meu que tem opções, né? O aplicativo hoje traz na tela de edição histórico de validações, que não tem nada para ser editado, mas ele ele traz como forma de visualização o e-mail. Aí sim tem a opção de alterar o e-mail. E aqui o histórico de alterações desse e-mail. No meio aqui ele só dá um aviso e altera. Então a gente vai trazer esse histórico aqui, mesma coisa. O e-mail também com a opção e o histórico em forma de timeline, como tá lá, só que esse é o novo padrão de timeline, tá? O aviso aqui. Se ele quiser alterar o e-mail, vai ter que clicar aqui no e-mail no da estrada meio novo e meio recente. A deixa eu fazer aqui para vocês. Hoje era um modalizar essa questão. Hoje é modal, vai passar sem um slider, não era na tela, né?

  

### 00:51:05

**Thaiana Lima:** Como aquele outro padrão. A infância ela tem um conjunto de dados bem maior, né? Eh, primeira coisa que eles até perceberam, a gente não não tinha colocado aqui, é que os os contatos, o telefone aqui da infância não tem opção de marcar o WhatsApp, que é o que a gente tem aqui, né? WhatsApp, sim ou não? No poss telefone. A ideia é que a gente leve para lá a marcação. Vai ser, será que vai ser usado para alguma outra personalidade?

**CAMILA MAURA MOREIRA DA SILVA:** Como assim? Marcação de de que é Ah,

**Thaiana Lima:** de possuir WhatsApp. É essa aqui.

**CAMILA MAURA MOREIRA DA SILVA:** sim.

**Thaiana Lima:** Possui WhatsApp.

**CAMILA MAURA MOREIRA DA SILVA:** Isso, isso, isso é importante, sim.

**Thaiana Lima:** Hoje não existe aqui na AB Infância, tá? Nem se criar,

**CAMILA MAURA MOREIRA DA SILVA:** Ah,

**Thaiana Lima:** nem se editar.

**CAMILA MAURA MOREIRA DA SILVA:** tá na aba, na aba infância. É bem complicado.

**Thaiana Lima:** Contato da infância.

**CAMILA MAURA MOREIRA DA SILVA:** Contato da infância.

  

### 00:51:58

**Thaiana Lima:** Isso e foi feito eh

**CAMILA MAURA MOREIRA DA SILVA:** Contato do quê? da da da criança.

**Thaiana Lima:** do familiar, né? Se esse pantuário da criança. Posso colocar o contato familiar aqui? Foi algo que que o pessoal se dedica da do da aba

**CAMILA MAURA MOREIRA DA SILVA:** Ah, tá. Acho que vale botar aqui é o WhatsApp.

**Thaiana Lima:** de acolhimento,

**CAMILA MAURA MOREIRA DA SILVA:** Acho que vale.

**Thaiana Lima:** colocou aqui.

**CAMILA MAURA MOREIRA DA SILVA:** Acho que vale.

**Thaiana Lima:** Beleza. Mas a gente não usa esse aqui nos nas rotinas para WhatsApp. A gente só usa esse contato do cadastro,

**CAMILA MAURA MOREIRA DA SILVA:** Sim, sim. Mas aí viabiliza.

**Thaiana Lima:** tá?

**CAMILA MAURA MOREIRA DA SILVA:** Vai que vai que pro futuro.

**Thaiana Lima:** Isso.

**CAMILA MAURA MOREIRA DA SILVA:** Tá falta.

**Thaiana Lima:** Beleza. Quear lá de endereço. Vou até aqui também que tem um outro endereço da ab infância. Os dados familiares. A gente tem aqui a criação de contato hoje aqui pelo pelo modal.

  

### 00:52:48

**Thaiana Lima:** Deixa euar aqui. Eh, ficaria aqui no slider também identificação do contato e os dados do contato. Se eu tenho que rolar aqui. Medida protetiva. A gente tem também cadastro de medida protetiva aqui pela tela de edição e de acolhimento. Se não tiver nenhum, ele exibe aqui é uma opção de colocar o acolhimento. tem uma tela própria. Então aqui a gente já entra num

**CAMILA MAURA MOREIRA DA SILVA:** Aí isso precisa ser uma tela própria ou isso pode ser um slide? Porque às vezes é tão pequenininho, né?

**Thaiana Lima:** é eh no tamanho que tá aqui, acho que no máximo que ele aumenta é quando selecionar um caso que ele exibe ali embaixo, mas não fica grande não.

**CAMILA MAURA MOREIRA DA SILVA:** Ah,

**Thaiana Lima:** Eh,

**CAMILA MAURA MOREIRA DA SILVA:** e telas às vezes muito pequenas,

**Thaiana Lima:** sim.

**CAMILA MAURA MOREIRA DA SILVA:** de repente um slider resolve incluir,

**Thaiana Lima:** Isso aqui é chamado.

**CAMILA MAURA MOREIRA DA SILVA:** cadastrar, editar, tudo isso não precisa ser uma tela nova. Yeah.

  

### 00:53:53

**Thaiana Lima:** Isso é chamado daqui e é chamado da lista de crianças da instituição de acolhimento.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Thaiana Lima:** Vão ser unificado.

**CAMILA MAURA MOREIRA DA SILVA:** Bendit.

**Thaiana Lima:** A gente teria que refazer essa tela aqui. Pronto. Eh, deixa eu copiar é medida protetiva slider. Não é acolhimento aqui. Então a gente assume essa essa questão que eles já tinham feito, só que versão tela, né? Você pegar isso aqui e redimensionar aqui no slider. da protetiva também é pequenininho. Hoje ele era modal de slider não tem muita muita questão. Social caso. Só se tiver mais de um caso. Eu cliquei aqui, ele já veio um, mas se tivesse mais de um, ele iria dar a opção de desempatar. Só só isso. Beleza. Acho que passaram todos os campos editáveis. As outras abas elas não aparecem na edição nem na inclusão, que é aba de pessoa presa. Eh, então a gente vai fazer na visualização, né? Como a gente tem que fazer um pacote, então a busca, inclusão, edição e a visualização.

  

### 00:55:14

**Thaiana Lima:** Deixa eu volar aqui na onde eu tava aqui. Essa aqui é a próxima que a gente vai fazer para eh complementar, né? Essa parte aí. ela tem, ela pode exibir algum, alguma coisa que a mais, né? A, a pessoa presa, ela tem vários dados ali, nada editável, mas é visualizável, vamos dizer assim. Então, eu acho que é isso. A pessoa, ela é cadastada também a parte da caixa de intimação, além da parte da pauta. Então, provavelmente faz sentido que seja uma das primeiras coisas que a gente vai colocar em sprint, né? dependendo aí da da priorização do segundo pacote de responsabilidade. Algum comentário sobre design, alguma questão? Beleza. Vou passar então para próximo. Eh, agora acho que a gente pode passar paraa tutela, né? A gente combinou de dar uma olhada no escopo de tutela.

**CAMILA MAURA MOREIRA DA SILVA:** Iso.

**Thaiana Lima:** Deixa eu recuperar aqui o backlog que tá aberto em várias. Vamos lá. Tá carregando.

**CAMILA MAURA MOREIRA DA SILVA:** Так.

  

### 00:56:51

**CAMILA MAURA MOREIRA DA SILVA:** Yeah.

**Thaiana Lima:** Essa aba aqui tem tudo que a gente já escreveu de fato como iso e o que ainda precisa ser escrito, porque as reuniões com a Dra. Flávia sempre trazem coisas novas, né? a gente já apresenta para ela tentando direcionar, já explicamos, ela já entendeu essa parte que eh faz um, quanto mais você coloca coisas, mais ela vai demorar e mais às vezes eles consideram algumas questões essenciais e também tem a comparação sempre com o se que acaba trazendo outras funcionalidades, né, já que a ideia é deixar de fato de usar o se fase dois, ela já tem coisa assim, isso aqui tudo a gente já tirou do que era um escopo só, tá? que eram são configurações e campos extras, mas que ainda tem que na fazer um a gente já fez fez assim desenvolvido entreguem sprint todo o básico de estrutura de PAS, eh a listagem, criação tudo mais, etiquetas, sigilo, associação, inclusão de andamento manual, árvore, foi entregue a árvore inicial com upload de documento, não é escrita ainda. Um, as funcionalidades básicas já estão até adiantadas.

  

### 00:58:18

**Thaiana Lima:** Aqui a gente tem a continuação dos eventos por conta da tela de eventos de reunião que eles usam ser unificada com os outros tipos de evento. Então, criação do eventos de atendimento que eh não impede que eles usem, né? Eh, eles podem criar pautas, os órgãos deles funcionam normalmente, eh, pelo menos as configurações e poderia usar agendamentos de pauta interna, que é esse evento atendimento, é isso, né? ajamento que o próprio órgão faz. Aí trouxe um das sugestões que o Diogo deu na última, que é permitir copiar o link do documento para ele abrir direto naquele documento. Até fazer uma referência que hoje não tem. Hoje existe o link pro PA, ele abre o PA, mas não o documento específico. Reaproveitamento de documentos. Aqui a gente vai ter que é uma interceção com o verde um. O verde um fez lá na cota a o design novo de aproveitar documentos. Então é ideia que a gente reaproveite esse design aplicando para as abas de PA. PA não tem as mesmas abas que o caso tem, né, no reproveitamento.

  

### 00:59:20

**Thaiana Lima:** E aí vem os documentos. A gente tem a escrita do documento pelo editor, né, que é parecida com a cota, não é exatamente igual que ela tem dados diferentes de cabeçalho rodapé, mas rodapé é bem parecido, cabeçalho é um pouquinho diferente.

**CAMILA MAURA MOREIRA DA SILVA:** Eles estão eles estão também sendo eh concebidos considerando a ida ao via levar esses documentos pro via como fosse como caso não processual, por exemplo, você seleciona que elementos do PA você gostaria de levar para o via e lá ele Yeah. faz a a redação da

**Thaiana Lima:** até então não não surgiu esse essa questão porque a gente baseou no escopo de 2024, não existiu via.

**CAMILA MAURA MOREIRA DA SILVA:** humade

**Thaiana Lima:** Então, conforme a gente vai fazendo, a gente vai fazendo as reuniões com a Dra. Flávia, a gente vai trazendo as coisas novas que o Verde trouxe de lá para cá. Mas eu acho que eu ainda não falei sobre o via.

**CAMILA MAURA MOREIRA DA SILVA:** certo é porque, por exemplo, incluir documentos em processos de pelo editor do sistema. Aí a gente tá é,

  

### 01:00:19

**Thaiana Lima:** É escrita.

**CAMILA MAURA MOREIRA DA SILVA:** então que vai ter um modelo, aí você edita aquele modelo que a pessoa inclui e e gera ali dentro a o documento. parte do PA, não sei que petição, o que que é que eles fazem, porque enfim, você consegue fazer isso no dia hoje, de repente trabalhar no editor agora, mas

**Thaiana Lima:** Mas eles têm modelos de de IAC que sejam para esses tipos de documento, que aqui não é documento processual, é despacho,

**CAMILA MAURA MOREIRA DA SILVA:** é o via,

**Thaiana Lima:** é ofício, é um conjunto grande.

**CAMILA MAURA MOREIRA DA SILVA:** o via já é usado hoje para fazer, não em ampla porque a gente não divulgou, mas ele já é usado conectado é o sei. Então você já consegue sair do se direto no via e usar o via como chat dentro do se. Então eu diria que tem essa possibilidade sim.

**Thaiana Lima:** F.

**CAMILA MAURA MOREIRA DA SILVA:** Você pode exportar do se pro via e trabalhar no via ou você pode usar o chat e trabalhar dentro do se com com o via.

  

### 01:01:20

**Thaiana Lima:** Tá tá aí falar. Ah.

**Talita Ribeiro:** Não, eu ia perguntar justamente isso, né? Porque hoje do fluxo do verde a gente sempre passa dados de processo. Não sei se tem alguma regra de negócio associado nisso lá. Eh, mas só verificar, já que a Camila falou que eu já usam isso também não sei, mas aí seria eles precisam ser comunicados, não sei exatamente como é que funciona, que a gente vai usar ele de forma diferente ou não, vai ser transparentes para ele. A gente manda alguma coisa e e os documentos e segue lá.

**Thaiana Lima:** Так.

**Talita Ribeiro:** Eles treinam um modelo específico para a geração de peças processuais pro verde.

**Thaiana Lima:** เฮ

**CAMILA MAURA MOREIRA DA SILVA:** Você pode usar um modelo, você pode, você pode usar seu próprio modelo dentro do Via ou você pode deixar a, é, ele tem vários níveis de flexibilidade para usar 100% seu modelo ou com flexibilidade no uso do modelo. Então assim, eh, aí você pode incluir ali,

**Talita Ribeiro:** Então,

**CAMILA MAURA MOREIRA DA SILVA:** você cria, você cria um acessor, coloca um modelo ali e aí ele vai fazer conforme a tua modelo, o teu modelo, tua formatação.

  

### 01:02:20

**CAMILA MAURA MOREIRA DA SILVA:** Então, diria que se você tiver um modelo, você consegue usar ele dentro do L.

**Thaiana Lima:** Tá, isso é, a gente tem que conversar com a Dra. do Flávio, talvez, porque a gente já validou com ela um bloco de não só de escrita do documento,

**CAMILA MAURA MOREIRA DA SILVA:** Uhum. Sim. Uhum.

**Thaiana Lima:** o documento ele tem um fluxo de de aprovação, devolução. Eh, existem blocos que isa insistiu muito nos blocos, que ela conseguisse ver a lista de documentos nessas visões de blocos que eles têm hoje, assinatura, bloco interno.

**CAMILA MAURA MOREIRA DA SILVA:** Sim, sim. tá replicando sei.

**Thaiana Lima:** Então,

**CAMILA MAURA MOREIRA DA SILVA:** Eu entendi.

**Talita Ribeiro:** Assim,

**CAMILA MAURA MOREIRA DA SILVA:** Tá replicando sei.

**Talita Ribeiro:** eu, He. Acho que a gente tem que trazer a questão do Via como um auxiliador. Agora só me preocupa e justamente até quando surgiu o próprio workspace de a gente fazer uma simples substituição. Acho que é uma coisa adicional, né? Eu tô entendendo que é adicional isso.

  

### 01:03:05

**CAMILA MAURA MOREIRA DA SILVA:** Sim, sim. Eu acho que ter a possibilidade,

**Talita Ribeiro:** É.

**CAMILA MAURA MOREIRA DA SILVA:** tal qual o hoje um caso não processual tem de você selecionar o que você quer levar para ele e e ela poder trabalhar lá nele, trazer ele de volta, de repente aquela melhoria de HTML, de repente ele vir pra tela de edição que possa ser compartilhado já pendência, etiqueta, enfim, o que for que quiser fazer dentro do do do processo administrativo, do documento que tá sendo criado e compartilhado pensão. Mas assim, dar a possibilidade da pessoa usar para ela não fazer isso manualmente ou dado verde ou manualmente dado via, ela tem a possibilidade de usar o via.

**Thaiana Lima:** Agora perguntar que eu faço produtora, isso é fase um essencial porque a gente tá aumentando o escopo.

**CAMILA MAURA MOREIRA DA SILVA:** Pois é, eu tô aqui, ó, para diminuir, desculpa, tá, gente? Isso aí não é fase um. Se tá pronto, se tem já algum editor ali, fase dois é levar pro via, tal qual a gente fez com o o com o verde de maneira geral, né?

  

### 01:04:05

**CAMILA MAURA MOREIRA DA SILVA:** Fase dois foi o caso não processual por dentro Угу.

**Thaiana Lima:** Beleza. Então, esse conjunto eh para ela poder criar, editar e ter todo o fluxo de revisão, devolução, aprovação, eh, entre estagiários e e a defensora, baixar a árvore, né, como a gente faz hoje no verde, é um PDF, uma pasta. Eh, os logs que a gente tava conversando de de T, os blocos que são as listagens, o encaminhar PA também poder encaminhar de um pro outro. Isso aqui ficou meio para trás porque ela ficou meio confusa lá na definição de processo de trabalho mesmo deles. O arquivá também era algo muito simples e tomou uma proporção maior que ela ia discutir com o próprio conselho, porque quem pode arquivar PA é o conselho. E aí falou: "Ah, o conselho vai entrar no verde para achar os PA, como é que ele vai funcionar dentro do verde?" A gente não teve essa resposta. Então o arquivar ele tá aqui com uma forma mais simples, mas ele precisa de uma definição de fluxo de trabalho mesmo, né? Pra gente colocar isso no verde.

  

### 01:05:11

**CAMILA MAURA MOREIRA DA SILVA:** Aí vira fase três.

**Thaiana Lima:** E aí é, mas aí se não tiver um arquivar, o PA nunca vai ter um status como caso tenha de fechado,

**CAMILA MAURA MOREIRA DA SILVA:** Entendi,

**Thaiana Lima:** entendeu? Porque a o ciclo de vida do PA,

**CAMILA MAURA MOREIRA DA SILVA:** entendi.

**Thaiana Lima:** depois que ele nasce, ele pode acabar ou encerrado ou arquivado. Tem duas situações e tem e temas específicos.

**CAMILA MAURA MOREIRA DA SILVA:** Encerrado no setor.

**Thaiana Lima:** E po

**CAMILA MAURA MOREIRA DA SILVA:** Encerrado no setor. Arquivado. Tem até mais, mas se tiver seguindo eu sei.

**Thaiana Lima:** eh não tá segindo C.

**CAMILA MAURA MOREIRA DA SILVA:** Mas eu entendi. Entendi. Pelo menos a funcionalidade,

**Thaiana Lima:** Exatamente.

**CAMILA MAURA MOREIRA DA SILVA:** tá? pelo menos a funcionalidade pronta e a definição de quem pode fazer ou não.

**Thaiana Lima:** É, a gente tem Tem quem quem poderia,

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** tem a parte, qual é a hipótese?

  

### 01:05:58

**Thaiana Lima:** Será que é só nessa hipótese aqui da deliberação e o andamento que se iria criar no PA? Então assim, o básico que a gente tem agora, eh, quando eu mostrei isso para ela, ela questionou como é que iria o conselho superior iria entrar no verde para arquivasse. Ele faz isso muitas vezes em lote para a gente tem uma reunião que decidem vários PA ao mesmo tempo lá no no sei e aqui eh não tinha essa informação. Então a gente tem o PA arquivado por PA. A gente pode fazer ele ser que vai em lote, pode, mas tem que entender se essa é a solução, se aí precisa de uma listagem específica pro conselho para saber o que que precisa ser

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Thaiana Lima:** arquivado. É,

**CAMILA MAURA MOREIRA DA SILVA:** Oi.

**Thaiana Lima:** é uma questão de definição que a gente não tem.

**CAMILA MAURA MOREIRA DA SILVA:** Sim, por enquanto não encerra, não arquiva. que quando eles tiverem essa definição, aí a gente faz faz em lote, facilita a vida, já que depende de um, depende de uma decisão de conselho que não se reúne, eu não sei, eu acho que se reúne uma vez por mês,

  

### 01:07:06

**Thaiana Lima:** Então isso não lembra.

**CAMILA MAURA MOREIRA DA SILVA:** nem é algo que vai ser encerrado toda na rotineiramente, entendeu? Eu imagino

**Thaiana Lima:** Pode ficar para depois dar aqui para fazer dois. E aí vem relacionamento com o caso, porque pela pelo fluxo mesmo de vida, ele pode virar um caso processual depois que a ação é é distribuída a partir do PA. E ele pode também ter relação com o caso que já gerou essa demanda ou então eles podem criar um caso para poder falar com o assistido no aplicativo. Tem relacionamentos possíveis com CP e CNP. Então esse conjunto aqui é para isso, para permitir do CP relacionar um PA, do PA relacionar o CP, visualizar o link entre os dois atalho. A eh criar também, já que depois que eles criam distribuição, a gente pode criar o caso automático, mas se não for automático, ele tem o botãozinho de criar CP com aquelas facilidades para preencher o que a gente conseguir para preencher. Nem todos os dados batem, né? Mas ele continuaria só eh complementando o que for necessário.

  

### 01:08:10

**Thaiana Lima:** Repaproveitar arquivo de um pro também foi o que pediu. Ah, eu preciso reaproveitar um documento que tá lá no caso relacionado,

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** mas eu tô no PA. Então, ao invés de eu ir lá, baixar, subir aqui, eu reaproveitar o que tiver relacionado, o caso que tiver relacionado, tá? um conjunto maior aqui e tem a própria distribuição. A distribuição é outro grupo complicado em si, não pela distribuição em si, mas porque eles trouxeram que acontece no PA e aí acontece em outros lugares também, outros a gente já ouvi falar em outros núcleos, que é o próprio órgão ser parte. O órgão ele é a personagem da distribuição, ele é a personagem do caso, né? E eles criam dezenas de duplicatas de de jotas para

**CAMILA MAURA MOREIRA DA SILVA:** Eita\!

**Thaiana Lima:** pros órgãos. Hoje se você buscar lá um núcleo no verde, eu vai trazer com cadastro de PJ n implicado.

**CAMILA MAURA MOREIRA DA SILVA:** Nossa,

**Thaiana Lima:** E porque é a gambiarra, a forma que eles têm de colocar o órgão como personagem da distribuição e do caso é como pessoa jurídica.

  

### 01:09:12

**CAMILA MAURA MOREIRA DA SILVA:** entendi.

**Thaiana Lima:** Só que eles não se organizam para usar sempre o mesmo. Então se o núcleo regional cria um outro núcleo da capital pode criar outro. Tá? Então a ideia é que a gente tente minimizar essa os impactos e controlar esse cadastro. Então na distribuição e no caso e no PA eu vou poder dizer que tem um órgão participando ali, só que ele não vai poder mais ter todos esses cadastros.

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** A gente vai ter que fazer uma alteração no cadastro para ser marcado lá se tá com CNPJ da Defensoria ou se ele marcar de que aquilo é um órgão, né? ou talvez vendo aceito, ali, talvez vio aceia automaticamente cadastrar um PJ, não deixar ninguém cadastrar mais do outro PJ com o mesmo nome do órgão que já existe e tudo mais. Então ele conseguiria ter um cadastro limpo de PJ de órgãos, não podem ser mexidos nem duplicados e ele conseguiria inserir isso na distribuição como personagem ou no caso como personagem. Fala aí,

**Talita Ribeiro:** É, essa questão de A Thaiana colocou isso como uma linha, mas na verdade é muita coisa, né,

  

### 01:10:21

**Thaiana Lima:** não é?

**Talita Ribeiro:** Thaiana?

**Thaiana Lima:** Porque aqui é a tela da distribuição.

**CAMILA MAURA MOREIRA DA SILVA:** Не.

**Thaiana Lima:** Eh,

**Talita Ribeiro:** É distribuição.

**Thaiana Lima:** aqui embaixo estão os impactos para isso funcionar.

**Talita Ribeiro:** É, agora vamos lá, Camila. A gente tá pensando num num bloco mínimo, certo? a gente tem, a verdade, algumas situações. Essa foi eh eh eh essa que a Thaiana falou, né, de a gente poder criar um órgão e não deixar ninguém colocar o o órgão como eh cadastro de novo novas pessoas e personagens, né? Eh, essa sugestão que a gente deu, ela é a completa,

**CAMILA MAURA MOREIRA DA SILVA:** Não.

**Talita Ribeiro:** mas a gente poderia tentar tratar isso de uma maneira reduzida, fazendo, só que a gente não sabe qual seria o impacto. Como seria ser reduzida? a gente poderia tratar o passivo via banco. A gente trata o passivo de todas as implicatas que a gente tem de defensoria como pessoa jurídica. Eh, faz uma criação em banco e forçando realmente uma a a os órgãos serem pessoas jurídicas com o CNPJ da Defensoria para ele poder ser incluído e acredita que o usuário não vai mais incluir ninguém.

  

### 01:11:36

**Talita Ribeiro:** E aí numa fase dois a gente faz esses essas travas, porque o que o que faz esse bloco aí crescer são as travas. é a gente alterar o eh alterar o cadastro de pessoa, alterar edição para para evitar com que o usuário possa eh colocar um item

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Talita Ribeiro:** eh um órgão eh já existente, eh é alterar o próprio pontuário, porque agora o a pessoa jurídica vai ter também um o órgão vai ter também um prontuário, né, para ele. E isso a gente vai ter que analisar isso com muito carinho, porque um órgão com prontuário, você imagina quantos casos vão estar associados, aquela tala já é super complexa, não vai ser uma visualização simples, assim, a gente pode ignorar tudo isso para criar uma primeira versão e depois fazer esses ajustes como um ponto de melhoria. Não, vamos fazer essa trava aqui, uma melhoria de uma tela ali.

**CAMILA MAURA MOREIRA DA SILVA:** Ir

**Talita Ribeiro:** Mas isso é uma perspectiva. O que vocês acham que pode ser melhor? né? Essa daqui foi a solução que eu acho que a gente tinha escolhido junto com a equipe de desenv, né, que seria melhor, tal, seria tratar o os órgãos da Defensoria como PJs, né, para facilitar o fluxo que hoje já existe pra gente não eh mas a gente também poderia criar uma forma de incluir o órgão como personagem também o próprio órgão, não seria pessoa jurídica, como seria, só que nada do que funciona hoje paraa pessoa jurídica vai funcionar para esse órgão.

  

### 01:13:17

**Talita Ribeiro:** Então, não sei exatamente como é que isso ia funcionar. Eh, não sei se ele queria iria querer que eh ver situações específicas eh desse órgão. Lá na tela de distribuição, a gente também vai ter que fazer uma um ajuste para trazer. Então já é automático, né? Quando a gente cria a partir de um caso, uma distribuição, a gente já traz os personagens para como polo, ã, passivo, ativo, a gente já faz lá reaproveitando os dados de personagens do caso. Aí a gente não tem só personagem, a gente vai ter que pegar também o o próprio órgão que vai ser uma entidade separada, eh, na hora de listar os, entre aspas, toda vez que a gente for listar os personagens, a gente vai ter que listar os personagens e também os órgãos associados. Então vão ser outros tipos de impacto que a gente vai ter, que também vai ter impacto, entendeu? Então a gente tinha visto internamente que o melhor seria tratar isso como pessoa jurídica. Aí esse bloco todo é para resolver o problema e evitar surgir novos.

  

### 01:14:19

**CAMILA MAURA MOREIRA DA SILVA:** Eu

**Talita Ribeiro:** Então que a gente pode fazer isso, entendeu? faz um primeiro, acredita que ninguém vai fazer besteira e depois vem com

**Thaiana Lima:** que vai que fazem todo dia. Eles criam cadastro duplicado e sim, muita frequência.

**CAMILA MAURA MOREIRA DA SILVA:** ia falar, né? Eles já fazem, né, cara? Prevenção de eles, eles acham um jeitinho de fazer. Alguém descobre, eh, Eh,

**Talita Ribeiro:** Assim, eu também não acho, tá, Camila, que a pontuação disso vai, eu até falei com Thaiana, né? Não, acho que a pontuação para ver de um vai ser alta disso e eu acho que dá para subir, eu acho que dá pra gente dividir as equipes. Eu acho que essa parte aí ela ela é uma ela é um bloco de alteração de funcionalidade que ela é genérica. Ela ela tá ali como no bluco de no grupo de tutela, porque tutela pediu que órgão fosse eh personagem de caso e de distribuição. Mas explica qualquer que seja o caso, agora os usuários vão poder colocar o órgão como personagem.

  

### 01:15:23

**Talita Ribeiro:** A gente poderia passar esse bloco aqui para ver de um e eu acho que a pontuação ia ser uma média ali, acho, tá? De uns três pontos cada uma, chutando muito, tá?

**Thaiana Lima:** Pera iso aqui considere que aqui eu tô mexendo em cadastro de pessoa e na distribuição que vai

**Talita Ribeiro:** Hã.

**Thaiana Lima:** vir também do PA. Então tem que ter tudo com responsabilidade, aí aumenta a pontuação. M.

**Talita Ribeiro:** Ah, tá. Ah, é. É, mas já vai ter criação e é, não é assim. É, pois é, talvez não,

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Talita Ribeiro:** eu tô falando aqui por alto, né? Talvez não vale a pena porque aí o cadastro edição de pessoas já vai ter sido feito pelo verde dois, aí vai virar uma salada. É, mas assim, não acho que vai ser tão grande de qualquer forma uma média ali de pontuação, porque assim, é uma trava, é uma trava que a gente vai colocar em várias telas. Ah, evitar que o usuário faça isso, evitar que us gerar um alerta aqui.

  

### 01:16:12

**Talita Ribeiro:** Então, assim, não é uma coisa extraordinária, só são vários impactos pequenos, né?

**Thaiana Lima:** Talvez isso aqui tem um pacto maior, tem uma listagem num prontuário uma listagem diferente. diferente, porque isso ao longo do tempo vai causar com que um prontuário de um PJ, de um órgão, seja gigante.

**Talita Ribeiro:** É, mas aí o que que eu iria resolver talvez seria desabilitar prontuário de órgão

**Thaiana Lima:** Sim, mas para isso a gente tem que criar uma lista mais simplificada para ele encontrar,

**Talita Ribeiro:** desabilitar a visualização,

**Thaiana Lima:** né?

**Talita Ribeiro:** entendeu? desabilita a visualização de prontuário de órgão paraa fase um e na fase dois a gente

**Thaiana Lima:** Mas como é que ele vai achar o Como é que ele vai achar o caso?

**Talita Ribeiro:** propõe pela busca de casa, Não.

**Thaiana Lima:** ele vai ter que fazer uma um filtro diferente, porque se eu listar todos os casos que ele tá associado sem saber, sem diferenciar os casos que eram de prontuário dele, que ele é parte, vai vir uma lista muito grande, ele não vai se achar. Tem pelo menos um filtro lá na busca de casa para diferenciar que eu quero buscar quem eu sou parte, uma coisa assim, personagem.

  

### 01:17:29

**Talita Ribeiro:** Eu acho mais menos pesado do que criar um prontuário pro órgão.

**Thaiana Lima:** Sim, é uma lista bem mais simplificada,

**Talita Ribeiro:** E também a gente tá falando de versão eh de MVP,

**Thaiana Lima:** mas ela é precisa existir.

**Talita Ribeiro:** né? Então assim,

**Thaiana Lima:** É.

**Talita Ribeiro:** a gente tem três três três pontos aqui. A gente faz, né? o mínimo do mínimo, que é é o mínimo necessário. as outras funcionalidades funcionarem, mas acreditando que o usuário não vai fazer besteira, né, de incluir duplicatos, porque aí a gente começa a ter um caótico, um ambiente meio caótico, ã, e deixa essa fase de melhorias para um ponton do desabilitando a tela também de prontuários, tá? A gente tem fazer tudo sem o prontuário, que é o mais pesado daí, com certeza, e fazer tudo, inclusive o prontuário para essa fase um.

**Thaiana Lima:** Acho que isso aqui também vai dar um bom trabalho, porque eu vou ter que unificar.

**Talita Ribeiro:** É, não, essa daí eu acho mais simples, porque é só nos dogmas da Defensoria. Se fosse de tudo.

  

### 01:18:30

**Thaiana Lima:** Mas esses órgãos já já tem casos pendurados. Eu vou ter que unificar os cadastros. Se um tem quatro cadastros,

**Talita Ribeiro:** Hum.

**Thaiana Lima:** tem que unificar os quatro cadastros e depois pegar todos os casos que tá nesses quatro para que a gente faz unificação de pessoa e ver se tem algum algum conflito e juntar.

**Talita Ribeiro:** É, mas esse aí, esse aí não tem como fugir. É, mas isso aí não tem como fugir.

**Thaiana Lima:** É, não, não tem como fugir. Fal assim,

**Talita Ribeiro:** E é banco.

**Thaiana Lima:** a não vai ser três pontos.

**Talita Ribeiro:** E é banco, né? Não, assim, mas é banco. Banco a gente poderia colocar na próxima sprint para eles fazerem isso. Tipo, fica bem separado, né? Acho que não atrapalha a entrega do deadline

**Thaiana Lima:** Três de banco. Kom.

**Talita Ribeiro:** aí. E é com vocês.

**CAMILA MAURA MOREIRA DA SILVA:** Deixa eu ver se eu ia perguntar, deixa eu ver se eu entendi. Esses rostinhos aí eles são elegíveis para serem pontuados e colocados em spent.

  

### 01:19:22

**CAMILA MAURA MOREIRA DA SILVA:** Eh, o que a gente já tem desenvolvido e disponível para homologação, foi disponibilizada a semana e de tutela. Acho que foi essa semana de de tutela, acho que essa semana ou foi semana passada, não me lembro. Mas enfim, eh, o que a gente já tem desenvolvido hoje ou que está a ser a ser entregue para homologação, eh, esse já é um primeiro pacote. E essas que você tá, vocês estão mostrando essas roxinhas, elas são melhorias desse pacote, complementações desse pacote.

**Thaiana Lima:** Não,

**CAMILA MAURA MOREIRA DA SILVA:** Não são novas.

**Thaiana Lima:** tudo tudo que eu mostrei até agora era parte do pacote do MV. Pois é, por isso que a gente sempre tentou cortar,

**CAMILA MAURA MOREIRA DA SILVA:** É muito grande mesmo, cara.

**Thaiana Lima:** entendeu? E a que a gente tira? a gente tira reaproveitar documento, a gente tira escrever pelo editor, a gente tira poder devolver uma aprovação, tudo. Não tudo, mas muita coisa realmente é importante.

**CAMILA MAURA MOREIRA DA SILVA:** E tudo isso aí tá, já tem iso escrita.

  

### 01:20:20

**CAMILA MAURA MOREIRA DA SILVA:** Os rostinhos não tem iso escrita. Ainda vai ser escritao paraís

**Talita Ribeiro:** Não, não tem.

**Thaiana Lima:** Isso não,

**Talita Ribeiro:** É,

**Thaiana Lima:** não

**Talita Ribeiro:** não tem.

**CAMILA MAURA MOREIRA DA SILVA:** não tem. Tá. Eh, a pergunta de vocês,

**Talita Ribeiro:** É o que a gente tá é o que que dá para a gente tá fazendo pro roxinho,

**CAMILA MAURA MOREIRA DA SILVA:** a pergunta de vocês.

**Talita Ribeiro:** que é um grupo grande,

**CAMILA MAURA MOREIRA DA SILVA:** Aham.

**Talita Ribeiro:** tem a ver só com esses rostinhos, só tem a ver com uma coisa, uma demanda, que é a demanda de colocar o órgão como personagem de casa, personagem e polo da distribuição. Só que só que para fazer isso, para fazer isso, a gente tem alguns impactos, por tem que ter o mesmo CP, todo mundo usa o mesmo CPF da Defensoria. Eles não querem colocar a Defensoria como personagem, que eles querem colocar o órgão.

**Thaiana Lima:** Ó, defensoria quer com possibilidade também.

**Talita Ribeiro:** É, e aí a gente vai ter hoje,

  

### 01:21:12

**Thaiana Lima:** Pode ser. Eh,

**Talita Ribeiro:** hoje a gente não, o que que tá acontecendo hoje? Eles querem colocar os órgãos, cadastrando os órgãos e só que sem o CPF. Aí chega lá na distribuição, não consegue colocar o CPF porque já foi utilizado o CNPJ,

**Thaiana Lima:** tem PJ.

**Talita Ribeiro:** desculpa, porque já foi utilizado antes. Aí o que que a gente quer fazer? Vamos forçar em banco,

**CAMILA MAURA MOREIRA DA SILVA:** Sem esse rostinho, eles teriam que fazer como eles já fazem hoje.

**Talita Ribeiro:** que eu não sei exatamente como é que é. Eu acho que eles não fazem hoje, né, T?

**Diogo Leite Mesquita:** Eles criam caso. Cada tutela coletiva tem um caso deles lá. Então eles têm uma, eles criam o caso. Primeira tutela coletiva, dizer que eles e esse órgão tem vários casos essenciais para ter o print.

**Talita Ribeiro:** Mas aí como é que eles fazem a distribuição com o CNPJ da Defensoria pro órgão? Eles não fazem, eles usam a Defensoria, né?

**Diogo Leite Mesquita:** problema não é nem a distribuição.

  

### 01:22:05

**Diogo Leite Mesquita:** Depois eles querem achar os casos que eles distribuíram,

**CAMILA MAURA MOREIRA DA SILVA:** Ja.

**Diogo Leite Mesquita:** entendeu?

**Talita Ribeiro:** É isso aí.

**Thaiana Lima:** Ó,

**Diogo Leite Mesquita:** Então eles,

**Thaiana Lima:** aqui tem exemplo,

**Diogo Leite Mesquita:** como eles criaram os casos, eles acham.

**Thaiana Lima:** ó, eu tenho produção. Tem só nessa linha aqui quatro do segundo núcleo de tutela com CNPJ. Aqui

**Diogo Leite Mesquita:** E aí abre aí um desses para você ver. Aí cada um desses vai ter vários casos associados.

**Thaiana Lima:** cada um desses tem um pronto próprio.

**Diogo Leite Mesquita:** É, se n

**Talita Ribeiro:** É, eles vão querer um prontuário, né?

**Thaiana Lima:** Eles vão querer algum tipo, é, nem que não seja esse aqui, mas uma listagem de casos.

**Diogo Leite Mesquita:** É que não é o caso agora, né? Você o, né? Verdade.

**CAMILA MAURA MOREIRA DA SILVA:** Vai ser o é o vir um

**Thaiana Lima:** Não, depois que distribuir eh caso.

**CAMILA MAURA MOREIRA DA SILVA:** caso.

**Thaiana Lima:** Ah, não tem como fugir.

**CAMILA MAURA MOREIRA DA SILVA:** Eu entendo que a gente também não pode prejudicar a experiência que ele já tem hoje.

  

### 01:23:01

**CAMILA MAURA MOREIRA DA SILVA:** a gente não pode criar um uma fase um, não diria nem um mínimo produto viável, mas a gente não pode ter uma fase um que retire coisas que ele já t hoje,

**Talita Ribeiro:** Eu acho que daria para eles continuarem utilizando assim,

**Thaiana Lima:** Sì.

**CAMILA MAURA MOREIRA DA SILVA:** que aí é amor.

**Talita Ribeiro:** né? Mas eles reclamaram muito desse uso aí. Mas se a gente for falar, ainda teria essa opção de de continuar fazendo isso, porque a gente tá tratando de caso aqui.

**CAMILA MAURA MOREIRA DA SILVA:** Mas se se for eh se for possível eles continuarem fazendo

**Talita Ribeiro:** aqui.

**CAMILA MAURA MOREIRA DA SILVA:** assim, mas já ter o ganho, que eles não podem perder. Mas assim, se eles já têm o ganho do PA e e continuam fazendo assim, porque isso tem mais a ver com o quê? Com distribuição.

**Thaiana Lima:** É, vai ter distribuição parte do PA.

**CAMILA MAURA MOREIRA DA SILVA:** Então, eh eh é um ganho. Bem, de qualquer forma, a estrutura já tá já tá feita, já tá pronta.

  

### 01:23:49

**CAMILA MAURA MOREIRA DA SILVA:** Então, tendo entendo que não prejudica,

**Thaiana Lima:** Ja. Yeah.

**CAMILA MAURA MOREIRA DA SILVA:** só replica o comportamento, considerando que na próxima fase eles aí sim eles teriam próprio prontuário, eles teriam

**Talita Ribeiro:** É outra solução também, deixar isso paraa fase dois.

**Thaiana Lima:** Mas sem a unificação, sem a limpeza dos cadastros.

**CAMILA MAURA MOREIRA DA SILVA:** isso aqui.

**Talita Ribeiro:** Eu acho que pelo menos a limpeza valeria só só ação de banco,

**CAMILA MAURA MOREIRA DA SILVA:** É, é,

**Talita Ribeiro:** entende?

**CAMILA MAURA MOREIRA DA SILVA:** tendo a tenda a concordar, tendo a concordar e a gente porque assim, a gente pode fazer um fechar esse pacote, tá tudo desenvolvido que eles já pediram, mais essas esses esse esse esse risquício que falta que a gente tá discutindo de backlog eh, é lá em cima que Thaiana mostrou eh mais esse pacote, fechar isso e falar Esse é um primeiro, essa é a primeira visão que vocês têm do do sistema. Esse é são as primeiras telas, é isso que vocês vão vão trabalhar. E o Diogo até sugeriu uma homologação assistida com eles, né?

  

### 01:25:04

**CAMILA MAURA MOREIRA DA SILVA:** gente homológico, eles observam como vai ser o comportamento e an tem suas ressalvas em relação a isso. Mas ter essa primeira versão, eu acho que eu acho que já é um já é um ganho, já é um adianto. Só ter o PA já é um ganho.

**Thaiana Lima:** Só complementando aqui o finalizar backlog, né?

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Thaiana Lima:** a gente tinha que fazer uma caso ela retorne que ela mencionou pro Diogo que a gente tá pedindo a lista de assuntos do PA tem assim uns três meses. Ela retornou uma ideia pro Diogo que o assunto não seria uma lista única, seriam dois níveis. tinha um eixo temático e tinha um outro assunto específico, o que altera o cadastro do PA, visualização do PA e edição, qualquer filtro que a gente use e assunto que já foi entregue em print. Então a gente precisa

**Diogo Leite Mesquita:** F o coordenador que mandou essa ideia FC2 níveis.

**Thaiana Lima:** tá, a gente precisava de uma decisão porque se isso forar a estrutura do assunto, a gente precisa voltar no que já foi desenvolvido e alterar.

  

### 01:26:19

**Thaiana Lima:** né? Agora é diferente e a gente não tem essa definição, nem a lista da para fazer a carga, né? Mas o mais importante, caral que me preocupou é a definição da estrutura do assunto.

**Diogo Leite Mesquita:** É, eu entendi, Thaiana, que tem um joguinho de empurra, né, dela falando que ia falar com Fábio e com Anderson e o Anderson e Fábio falando: "Não, a Flávia vai decidir, então talvez Eh,

**CAMILA MAURA MOREIRA DA SILVA:** Não é, não tô entendendo que é prioridade. Vai ser decidido. Vai ser decidido.

**Thaiana Lima:** Então, se ela decidir que vão ser dois níveis, a gente vai ter retrabalho de resolver.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi. Entendi.

**Thaiana Lima:** M.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi, entendi,

**Thaiana Lima:** desvimento.

**CAMILA MAURA MOREIRA DA SILVA:** entendi,

**Thaiana Lima:** Se ela só mandar a carga,

**CAMILA MAURA MOREIRA DA SILVA:** entendi.

**Thaiana Lima:** que era a ideia até então era essa, se ela mandar carga, a gente só coloca no banco os assuntos que já foram criados.

**Diogo Leite Mesquita:** A gente tem assunto principal e secundário, não poderia ser assim.

  

### 01:27:05

**Thaiana Lima:** Eu não

**Diogo Leite Mesquita:** Eu eu não sei qual que é o impacto que eles queriam nesses dois níveis,

**Thaiana Lima:** lembro.

**Diogo Leite Mesquita:** né? Mas já poderia usar como tem.

**Thaiana Lima:** É,

**Diogo Leite Mesquita:** M.

**Thaiana Lima:** é porque eu acho que não era, não eram dois assuntos diferentes. Era uma hierarquia, tinha um nível um e dentro desse nível um, ele quebrava em vários outros. Tanto que a planilha dela repetia linhas na na primeira coluna. Então eu não sei.

**Diogo Leite Mesquita:** árvore, né?

**Thaiana Lima:** Eh, parecia uma árvore de dois níveis assim,

**Diogo Leite Mesquita:** Incrível.

**Thaiana Lima:** mas aí tem que tem que entender porque eu só eu sei o que eu recebi ali daquela Excel que você enviou pra gente, mas não teve uma uma discussão de como isso ser usado.

**CAMILA MAURA MOREIRA DA SILVA:** assunto assunto que tem hoje. Mais um assunto. Livre não atende por enquanto.

**Thaiana Lima:** A gente não tem um assunto que tem hoje. Ela tá devendo pra gente a lista de assuntos.

  

### 01:27:58

**CAMILA MAURA MOREIRA DA SILVA:** É ela que tá devendo. Tá,

**Thaiana Lima:** Eh,

**CAMILA MAURA MOREIRA DA SILVA:** tá,

**Thaiana Lima:** a gente combinou que o PA teria uma seleção de assuntos.

**CAMILA MAURA MOREIRA DA SILVA:** tá.

**Thaiana Lima:** Acho que até que é músculo mesmo.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Thaiana Lima:** Mas de qual lista?

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Thaiana Lima:** Essa lista não chegou pra gente.

**CAMILA MAURA MOREIRA DA SILVA:** Nunca chegou.

**Thaiana Lima:** Eh,

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Thaiana Lima:** e aí chegou essa informação nova que estão, na verdade, discutindo que seriam dois níveis de assunto.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi. Não é porque se eles eles têm que saber que isso impacta em em retrabalho e atraso.

**Thaiana Lima:** É. Pois é, eu explico para ela.

**CAMILA MAURA MOREIRA DA SILVA:** Mas mas hoje como é que fica a questão do assunto se eles não passaram nada?

**Thaiana Lima:** A gente colocou exemplo lá no banco de coisas que eles falaram por exemp assim bem exemplo mesmo, vaga em creche, tá? Um exemplo fictício.

  

### 01:28:46

**Thaiana Lima:** A estrutura existe,

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

**Thaiana Lima:** eu consigo selecionar um assunto, mas o que tá cadastrado no banco de opção é fictício, é só para desenvolver.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi. Entendi.

**Diogo Leite Mesquita:** A gente ia colocar os de verde, mas a gente entende que eh é muito extenso aí. A gente tem certeza que muitos da eles não usam, né, no

**Thaiana Lima:** Eh, eles Uhum.

**Talita Ribeiro:** Cara,

**Thaiana Lima:** A gente mostrou para eles do verde,

**Talita Ribeiro:** e se a gente coloca nenhum nenhum,

**Thaiana Lima:** eles não quiseram usar.

**Talita Ribeiro:** porque assim,

**Thaiana Lima:** Não,

**Talita Ribeiro:** mas como é que a gente, quando a gente for transformar em em em caso, como é que a gente vai usar o assunto?

**Thaiana Lima:** não sei se vai usar ou se vai ter que ser a telinha que ele complementa os dados, porque matéria não tem assunto não tem.

**Talita Ribeiro:** Ah,

**Diogo Leite Mesquita:** a gente faz um trabalho,

**Talita Ribeiro:** assunto livre.

**Diogo Leite Mesquita:** né? S.

**Thaiana Lima:** ou tenta fazer um deparas, não sei se vai dar, dependente, depende de consistência essa lista.

  

### 01:29:32

**CAMILA MAURA MOREIRA DA SILVA:** Então, acho que é primordial ter essa lista.

**Thaiana Lima:** Pois é,

**CAMILA MAURA MOREIRA DA SILVA:** Antes de mais nada,

**Talita Ribeiro:** Cara,

**CAMILA MAURA MOREIRA DA SILVA:** ter essa lista.

**Talita Ribeiro:** na moral,

**Thaiana Lima:** ela é que a gente cobra e ela sempre responde assim:

**Talita Ribeiro:** eu eu iria usar,

**Thaiana Lima:** "Vou mandar hoje" e não manda.

**CAMILA MAURA MOREIRA DA SILVA:** Aham, entendi. Fal assim, olha, o projeto parou, não vai ter entrega se não tiver assunto,

**Talita Ribeiro:** ó,

**CAMILA MAURA MOREIRA DA SILVA:** tá?

**Talita Ribeiro:** só pens, eu acho que pensando só em impacto Yeah. impacto de várias coisas no verde que a gente usa assunto até se a gente quiser depois pensar no próprio pré-atendimento aqui, ó. Pré-endimento vai evoluir para isso daí também.

**CAMILA MAURA MOREIRA DA SILVA:** Ja.

**Talita Ribeiro:** Aí não vai tá e tá vinculado a assunto verde. Por que que a gente não coloca isso como assunto verde?

**Thaiana Lima:** Não, para atendimento acho que não encaixa aqui não.

**Talita Ribeiro:** os adicionais, mas o os adicion não se não sei as visualizações, o mais verde, as contabilizações, tudo que a gente faz com verde,

  

### 01:30:24

**CAMILA MAURA MOREIRA DA SILVA:** O que prejudica mais assim quando você abre para assunto livre são as estatísticas. Aí eu tenho que ignorar os assuntos e considerar o restante para conseguir ver estatísticas, deixar aberto.

**Talita Ribeiro:** porque o a minha sugestão seria colocar os adicionais que eles querem como assunto verde e aí a gente coloca lá uma flag dos assuntos. assuntos verde, como senos aqueles de tutela e a gente prioritariamente exibe talvez os doos de tutela para eles, entendeu?

**Thaiana Lima:** Mas a lista que eles mandaram não é uma lista única de assunto. Deixa eu ver se eu abro aqui que o jogo mandou. São dois campos aqui. Só deixa eu ver se eu consigo abrir no navegador. Acho que não. Tá dando erro para mim para baixar. Não sei que

**CAMILA MAURA MOREIRA DA SILVA:** Ô, ô,

**Thaiana Lima:** não foi possível baixar.

**CAMILA MAURA MOREIRA DA SILVA:** ô, Thaiana, Tita. Agora quando a gente, se vem, quando a gente for desenhar uma coisa nova, a gente vai perguntar assim: "Isso é desejável? Isso é necessário ou isso é eh eh

  

### 01:31:41

**CAMILA MAURA MOREIRA DA SILVA:** eh sei lá, desejável ou necessário?" Ah, isso é desejável.

**Thaiana Lima:** Sì.

**CAMILA MAURA MOREIRA DA SILVA:** Então não é prioridade, não vai ficar no MVP, porque se coletar o o a a a funcionalidade, o comportamento e não coletar na hora que que ele fala se aquilo é desejável, se aquilo é necessário, a gente depois fica assim: "E aí,

**Thaiana Lima:** É,

**CAMILA MAURA MOREIRA DA SILVA:** como é que eu vou desenhar um MVP se eu não sei o que que é necessário e o que que eu posso deixar para

**Thaiana Lima:** então,

**CAMILA MAURA MOREIRA DA SILVA:** depois?" Aham.

**Thaiana Lima:** mas essa revisão desse ano, Camila, já foi desde o começo nessa ideia.

**CAMILA MAURA MOREIRA DA SILVA:** Sim,

**Thaiana Lima:** A 2024 não foi que a Dra.

**CAMILA MAURA MOREIRA DA SILVA:** sim.

**Thaiana Lima:** Rafaela falou, a gente foi escrevendo,

**CAMILA MAURA MOREIRA DA SILVA:** Sim, sim.

**Thaiana Lima:** mas 2026 foi a palavra que eu tava usando com ela. É essencial. Isso é essencial para fazer um. E o problema é que eles sempre falam: "É, porque senão não consigo usar, não consigo sair do sei,

  

### 01:32:30

**Talita Ribeiro:** É,

**Thaiana Lima:** entendeu?

**Talita Ribeiro:** eu acho que o problema, especificamente do tela é que ele já tem um sei aí tudo que não, eles não querem. Tá. Não, mas aí não é vantagem entrar.

**CAMILA MAURA MOREIRA DA SILVA:** Se faz. Eu não quero perder essa funcionalidade.

**Talita Ribeiro:** É, exatamente. Eu já faço lá, então não. Se não fizer, eu não quero.

**Thaiana Lima:** Ainda tem outra que também mudou,

**CAMILA MAURA MOREIRA DA SILVA:** Так.

**Thaiana Lima:** que é o acesso ao PA. era só para órgãos de tipo tutela. E aí A gente conversou que os núcleos personalidades da capital também teriam acesso, então teria que voltar nas regras de acesso só para garantir eh trazer do do Verde um que fez o e-mail aqui pro tutela, que também tem e-mail pelo PA, mas Verdum já fez a tela nova, então vou ter que coordenar também essa mistura. E e aqui eu deixei eh deixei os as sugestões que o Diogo tinha mandado num outra reunião para saber se altera também, porque pode ter um impacto, né, por conta de muita de numeração que ele falou sobre cada documento de upload de ter número.

  

### 01:33:28

**Thaiana Lima:** E a regra que a gente seguia seguido verde é que só tem número um documento que é emitido pelo verde. Tipo, o ofício ele tem um número, a declaração tem um número, mas se eu fizer um upload de um documento qualquer, ele não tem número. Eh, então assim, tem algumas, eu deixei anotada aqui, tá? Eh, Diogo, algumas que você falou e outras que tal anotado também na época sobre o novo tipo de personagem que era um interessado não jurídico, porque não cabia não cabia os tipos de personagem que tem hoje.

**CAMILA MAURA MOREIRA DA SILVA:** Nossa\!

**Thaiana Lima:** Então assim, foi tipo, vamos deixar para depois, então, entendeu? Mas assim,

**CAMILA MAURA MOREIRA DA SILVA:** Okej.

**Thaiana Lima:** é na necessário, mas pode pode ficar ali para pra gente avaliar. Eu não sei se vocês vem alguma outra coisa do que eu já falei aqui de cima que possa também ir para pra fase dois.

**CAMILA MAURA MOREIRA DA SILVA:** A minha pergunta, a gente conseguiu, que eu não acompanhei, a gente conseguiu minimamente replicar a experiência que eles têm do sei no verde, então os procedimentos, os passos, as as funcionalidades que eles Tem eh doce hoje a gente conseguiu replicar pro verde,

  

### 01:34:49

**Thaiana Lima:** Não, 100% porque a gente não replicou as funcionalidades do que o se tem aqui.

**CAMILA MAURA MOREIRA DA SILVA:** é replicar no sentido

**Thaiana Lima:** E eu acho que seria suficiente, mas eu não tenho esse esse conhecimento tão forte do trabalho que eles têm hoje.

**CAMILA MAURA MOREIRA DA SILVA:** Tá.

**Diogo Leite Mesquita:** Só, só reforçando essa pergunta da Camila, uma das coisas que a Suiam parou, falou: "Não, é só criar uma árvore do verde,

**CAMILA MAURA MOREIRA DA SILVA:** M.

**Diogo Leite Mesquita:** tipo assim, pega o sisteminha verde aqui, bota aqui dentro, pronto, né? Sisteminha sei e bota aqui dentro". Mas enfim, a árvore talvez seja a parte mais importante que acho que o que foi pedido pelo Suiana, ela falou duas vezes com a gente. Então esse seja um um reforçando aí a pergunta da Camila, esse talvez seja o ponto mais importante.

**Thaiana Lima:** A árvore em si, a gente até fez em sprint com o upload e com seria complementada com a escrita do documento, que também é feita por parte da árvore

**CAMILA MAURA MOREIRA DA SILVA:** Eh, você consegue editar o número do do documento, que aí o sistema não gera.

  

### 01:35:48

**Thaiana Lima:** ou não?

**CAMILA MAURA MOREIRA DA SILVA:** Era, mas você consegue editar, fazer isso manualmente?

**Thaiana Lima:** Hoje não, ele tem um nome, você consegue editar o nome. Você pode botar um número no nome, mas é um número que você dá, não que o sistema controla, né, sequencial, né, prólogo e estaria hoje estaria no editor.

**CAMILA MAURA MOREIRA DA SILVA:** E essa a vantagem do editor é que se você fizer lá na segunda fase, quando fizer no via e devolver, você consegue fazer essa edição no editor do sistema.

**Thaiana Lima:** Consegue

**CAMILA MAURA MOREIRA DA SILVA:** Beleza. Opções de documento no editor do sistema.

**Thaiana Lima:** é o enviar para aprovação, devolver, assinar lá dentro,

**CAMILA MAURA MOREIRA DA SILVA:** Tá.

**Thaiana Lima:** finalizar.

**CAMILA MAURA MOREIRA DA SILVA:** Enviar documento P para revisão ou bloco. OK. Permite baixar a árvore. Documento de um processo. Hum. OK. A gente já baixa a árvore. Árvore de eventos. Árvore de documentos.

  

### 01:36:53

**Thaiana Lima:** Tá.

**CAMILA MAURA MOREIRA DA SILVA:** Tá.

**Thaiana Lima:** E aqui a gente só tem de documentos, né?

**CAMILA MAURA MOREIRA DA SILVA:** Aham.

**Thaiana Lima:** diferente do processo que a gente criou de eventos troque.

**CAMILA MAURA MOREIRA DA SILVA:** Aham. Uhum. Pastar árvore de documentos. Ok. É porque o o se ele é uma árvore de documentos no final das contas, né? Ele não tem eventos, eles são documentos. Terar árvore de documentos do processo para armas analógicos. OK. Eu acho que é isso. Não senti muita falta não. Ou não consigo tirar alguma coisa daí. Acho que tá meio me parece essencial,

**Thaiana Lima:** Tá. Daí vem ass.

**CAMILA MAURA MOREIRA DA SILVA:** tá? Me me parece essencial.

**Thaiana Lima:** Uhum. Essa aqui talvez a gente convença que não seria fase um, só que ela vai perder um pouco esse essa agilidade de trabalho por não ter o relacionamento com o caso.

  

### 01:37:35

**Thaiana Lima:** Mas hoje também não tem. Sei,

**CAMILA MAURA MOREIRA DA SILVA:** É, de repente a gente convence de que dá para começar, testa, vê como é. Beleza.

**Thaiana Lima:** né?

**CAMILA MAURA MOREIRA DA SILVA:** O o permitir distribuir a partir do processo administrativo,

**Thaiana Lima:** Isso aqui tem que vir junto disso aqui para usar o PJ, né? Ou quer que a gente defina,

**CAMILA MAURA MOREIRA DA SILVA:** tá?

**Thaiana Lima:** né? Se a gente definiu que eu fazer só a limpeza, aí teria que entrar com as de banco para ter a limpeza.

**CAMILA MAURA MOREIRA DA SILVA:** Tá. Tô entendendo que a fase um para ali naquelas que já estão escritas.

**Thaiana Lima:** Não, essa aqui não tá. É,

**CAMILA MAURA MOREIRA DA SILVA:** Mas aí essas não não as as que tem iso.

**Thaiana Lima:** e aqui também tem a revisão do assunto.

**CAMILA MAURA MOREIRA DA SILVA:** Acho que tem iso.

**Thaiana Lima:** Então, mas essa aqui ainda não tem a isso. Tô tô escrevendo. Essas aqui também a gente não tem isso, que é do assunto do núcleo.

  

### 01:38:34

**CAMILA MAURA MOREIRA DA SILVA:** Não.

**Thaiana Lima:** Acho que isso aqui a gente pode jogar.

**CAMILA MAURA MOREIRA DA SILVA:** Então vamos nas que já tem. Tá.

**Thaiana Lima:** Vou jogar para cá só para facilitar.

**CAMILA MAURA MOREIRA DA SILVA:** Isso, isso que eu tô falando. As que você já escreveu,

**Thaiana Lima:** Essas estão com is

**CAMILA MAURA MOREIRA DA SILVA:** isso fecha isso. Então, isso fecha um um primeir uma primeira fase. Temos um pedido não.

**Thaiana Lima:** Não, não. Não, aqui não fecha porque eu não tenho as listagens de documento, nem a distribuição, nem o assunto,

**CAMILA MAURA MOREIRA DA SILVA:** Esse assunto a gente tá 100% dependente, não tem como fechar nada sem esse assunto.

**Thaiana Lima:** né? Tá 100% sendo definido.

**CAMILA MAURA MOREIRA DA SILVA:** A gente já discutiu isso.

**Thaiana Lima:** Pois é, mas o mínimo que ela tem que passar é a carga de assunto, senão ela não vai conseguir usar o PA porque não tem assunto para escolher.

**CAMILA MAURA MOREIRA DA SILVA:** Entendi.

  

### 01:39:14

**Thaiana Lima:** É o mínimo ser o menor impacto, né? Mas isso aqui, ela escreveu o documento enviar paraa revisão e não ter onde liste está a revisão não faz sentido.

**CAMILA MAURA MOREIRA DA SILVA:** Obri.

**Thaiana Lima:** Precisa incluir isso aqui.

**CAMILA MAURA MOREIRA DA SILVA:** Aham. Tá bom. E o encaminhar também, né?

**Thaiana Lima:** É encaminhar PA de um órgão pro outro. É porque eles fazem não sei entrar, né? Expandam para outro departamento, eu acho. Não sei como funciona bem.

**CAMILA MAURA MOREIRA DA SILVA:** Tomando esses três blocos, a gente talvez já consiga falar. Essa é a primeira fase.

**Thaiana Lima:** É, seria até aqui mais a limpeza aqui, né, de de PJs e a tela da distribuição.

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Thaiana Lima:** uma separação aqui. Banco, banco, rotina. Nossa, essa aqui também não vou precisar, né, eh, só essa aqui que de consolidar as réplicas.

**Talita Ribeiro:** Acho que é.

**Thaiana Lima:** Cadê a distribuição? Tá aqui a réplica. Se não for avaliar essas questões aqui, seria então até essa linha aqui.

  

### 01:40:43

**CAMILA MAURA MOREIRA DA SILVA:** En feita bota aí, ó. Fase um. Tudo fase um.

**Thaiana Lima:** Aqui essa aqui é a equipe de banco.

**CAMILA MAURA MOREIRA DA SILVA:** Uhum. Aí daí para baixo. Faz. Ah, já tá em baixo. Perfeito. Ess esses aí fic Esses aí são aí. Tá bom,

**Thaiana Lima:** Isso. Pelo menos tirando essa parte diminuiu bastante.

**CAMILA MAURA MOREIRA DA SILVA:** ainda assim, diminuindo bastante, a gente tá olhando aí para meio do ano que vem.

**Thaiana Lima:** Tirando esse aqui de banco. 16. É que pontuar.

**CAMILA MAURA MOREIRA DA SILVA:** provavelmente no carnaval considerando um monte de coisa, ainda tem como logar Yeah. Ah,

**Thaiana Lima:** É, considerando que a sprint vai ser 100% de tela.

**CAMILA MAURA MOREIRA DA SILVA:** beleza. Tá bom. Pelo menos temos uma primeira concepção de fase aí para o que já foi feito.

  

### 01:42:12

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** Isso aqui eu não tinha chegado a falar com a Dra. Flávia ainda, a gente já tava discutindo o documento, né? Eu não marquei a reunião esse nas últimas semanas. Aí a ideia é voltar com ela em janeiro para finalizar alguma validação.

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** Aí fica na dúvida se a gente leva isso aqui para perguntar para ela ou se a gente já assume que isso aqui é fase dois. Ela não, ela só vai saber na fase dois.

**CAMILA MAURA MOREIRA DA SILVA:** Qual, qual, qual o pacote isso daí de impactos de relacionamento com o

**Thaiana Lima:** É o de caso. Eh,

**CAMILA MAURA MOREIRA DA SILVA:** caso,

**Thaiana Lima:** a gente é só com a definição da Dra. Rafaela, não chegamos nesse ponto com a Dra. Flávia,

**CAMILA MAURA MOREIRA DA SILVA:** se não,

**Thaiana Lima:** então não sei se ela vai sentir falta.

**CAMILA MAURA MOREIRA DA SILVA:** se vocês não discutiram ainda, se vocês não discutiram a essa altura, quase dois,

**Thaiana Lima:** Meu Deus.

**CAMILA MAURA MOREIRA DA SILVA:** porque senão a gente ainda vai ter que discutir coisa da fase um.

  

### 01:43:15

**CAMILA MAURA MOREIRA DA SILVA:** Eu tenho certeza, a gente já tá fechando fase do fase um. Vai,

**Thaiana Lima:** Hum.

**CAMILA MAURA MOREIRA DA SILVA:** alguma coisa vai surgir ou vai ser rediscutida aí no meio do caminho?

**Thaiana Lima:** Então tá aqui

**CAMILA MAURA MOREIRA DA SILVA:** Se você misturar, se abrir espaço, cara, fase fase um vai virar fase 1.1.

**Thaiana Lima:** isso eu acho que só falta então essa questão do assunto a distribuição, talvez só mostrar para ela como vai funcionar já com essa ideia do

**CAMILA MAURA MOREIRA DA SILVA:** Beleza,

**Thaiana Lima:** PJ e e aí fechou. ser a última reunião com ela.

**CAMILA MAURA MOREIRA DA SILVA:** beleza? OK. Essa reunião com ela,

**Thaiana Lima:** Pr gente é só escrever.

**CAMILA MAURA MOREIRA DA SILVA:** eu tô imaginando que vocês só vão fazer na no ano que vem.

**Thaiana Lima:** É sábando que vem.

**CAMILA MAURA MOREIRA DA SILVA:** Só ano que vem. Semana que vem já é ano que vem.

**Thaiana Lima:** É só ano que vem.

**CAMILA MAURA MOREIRA DA SILVA:** Ai, é semana que vem já é ano que vem.

  

### 01:44:00

**CAMILA MAURA MOREIRA DA SILVA:** Eh, é. ou na outra, nas outras, né, final de janeiro, né, outras, enfim, aí é como quem tá tocando aí, Diogo, fica com a com a ou manda um e-mail maroto aí, coloca todo mundo aí em cópia.

**Thaiana Lima:** É essa do assunto depende do que ela falar.

**CAMILA MAURA MOREIRA DA SILVA:** Vamos formalizar, mandar, mandar por e-mail, primeiro pela ter a sensação de evolução institucional e a segunda pela pelo registro formal de que estamos aguardando. Isso é um item essencial, essa definição é essencial.

**Diogo Leite Mesquita:** É, eu pensei a Thaiana mandar um e-mail pra gente, Camila, e a gente escalar, entendeu?

**CAMILA MAURA MOREIRA DA SILVA:** Pode ser,

**Diogo Leite Mesquita:** Aí a gente copia o a Flávia e o Fábio e o Anderson também. Ah.

**CAMILA MAURA MOREIRA DA SILVA:** pode ser, pode ser, porque senão, cara, nossa Yeah. Não lasca.

**Thaiana Lima:** Tá bom.

**Diogo Leite Mesquita:** meio tranquilo, tá? Mas falando do dos problemas que que a gente tá atrasado assim, um mês meio bem tranquilo.

  

### 01:45:05

**Thaiana Lima:** trquil

**CAMILA MAURA MOREIRA DA SILVA:** Ai ai. Meio fofo. Estamos evoluindo. Precisamos de algumas definições. Beleza. Fechamos.

**Thaiana Lima:** fechamos.

**CAMILA MAURA MOREIRA DA SILVA:** Show de bola. Que bom. Última reunião de requisitos. Ainda não, né? Essa ainda tem mais uma semana que vem antes de acabar o ano.

**Talita Ribeiro:** Quarta.

**CAMILA MAURA MOREIRA DA SILVA:** Beleza. Quarta-feira, então não vou falar até o ano que vem ainda. Mas eu vou botar o meu chapeuzinho de Natal. Fala aí,

**Yann Naylor Francisco:** Não, não, não vou me estender aqui não, mas só queria paraa semana que vem, se a gente puder tratar sobre uma melhoria, uma possível melhoria que solicitaram em relação a intimações, caso eu não lembre, alguém puder lembrar aqui, mas eu vou est presente, eu vou est presente na reunião, mas é sobre e já até para deixar aí vocês pensando né, principalmente Thaiana e Talita.

  

### 01:46:09

**Yann Naylor Francisco:** Eh, a gente tem recebido demandas dos usuários, principalmente os órgãos de coordenação, que criam uma possibilidade de, olha, eu tenho esse processo aqui, esse é um processo muito específico. Esse processo em específico, toda a intimação que chegar dele tem que vir paraa caixa da coordenação. E assim, eles queriam ter alguma configuração, seja na tela, seja em qualquer lugar que olha, eu determine que qualquer processo que chegar desse, qualquer intimação que chegar desse processo seja encaminhado para esse órgão. Pensar em algo nesse sentido ou se a gente vai engessar demais, pensar em alguma outra ideia, algum outro flucto. Só quero deixar aqui, não quero gerar a discussão agora, mas pra gente semana que vem conversar sobre isso.

**Thaiana Lima:** Mas isso é diferente do que o Dr. pediu do nas

**Yann Naylor Francisco:** O que que o Dr. Anderson pediu?

**Thaiana Lima:** últimas correspond acho que nas últimas duas quartas sobre o órgão poder se habilitar como destinatário da da intimação de uma determinada parte de um processo de uma parte. Aí todas as intimações desse processo dessa parte viriam pro órgão, ignorando qualquer qualquer regra da distribuição da

  

### 01:47:26

**Yann Naylor Francisco:** Isso tem uma,

**Thaiana Lima:** rotina.

**Yann Naylor Francisco:** Isso tem uma semelhança. Isso tem uma semelhança, mas eu não tô olhando só paraa parte, eu tô olhando pro processo no geral. Eh, porque a parte eu posso ter situações onde o cartório cadastra uma outra informação, mas o da parte é importante sim, mas esse eu tô vendo, tô vendo num quesito mais geral.

**Thaiana Lima:** Entendi. Eh, não sei se a ideia é tornar aquela,

**Talita Ribeiro:** Eu acho que tem alguma sobreposição, né?

**Thaiana Lima:** é porque parece que é é tornar opcional a parte na definição do Dr. Anderson que era obrigatório.

**Yann Naylor Francisco:** Então,

**Thaiana Lima:** Agora é opcional sempre,

**Yann Naylor Francisco:** amadurecer com isso,

**Thaiana Lima:** qualquer um pode. É, mas aí é importante Dr. Anderson, tá?

**Yann Naylor Francisco:** sem problema.

**Thaiana Lima:** Porque altera a definição dele.

**Yann Naylor Francisco:** Eu não sei se ele vai tá, tá bom?

**Thaiana Lima:** É,

**Yann Naylor Francisco:** Mas é isso.

**Thaiana Lima:** pois é.

**Yann Naylor Francisco:** Veio dele também. De qualquer forma, ele tá ciente disso também.

**Thaiana Lima:** Anotado aqui.

**Yann Naylor Francisco:** Tá bom. Falou.

**Talita Ribeiro:** Gente,

**Yann Naylor Francisco:** Era isso.

**Talita Ribeiro:** feliz Natal aí para vocês, tá?

**Yann Naylor Francisco:** Feliz Natal,

**Talita Ribeiro:** Até a próxima semana.

**Thaiana Lima:** Natal.

**CAMILA MAURA MOREIRA DA SILVA:** Valeu, meu povo.

**Yann Naylor Francisco:** pessoal.

**CAMILA MAURA MOREIRA DA SILVA:** Feliz Natal.

**ICARO LUIZ ALBAR EDUARDO:** Não,

**Eduarda Alves:** Feliz Natal.

**ICARO LUIZ ALBAR EDUARDO:** tá pessoal.

**Eduarda Alves:** Tchau.

**CAMILA MAURA MOREIRA DA SILVA:** Tchau. Tchau.

  

### **A transcrição foi encerrada após 01:50:04**

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
