---
tipo: transcricao
data: 2026-12-09
reuniao: "[[2026-12-09 - Alinhamento Requisitos Verde]]"
tags:
  - transcricao
  - verde
---

# Alinhamento Requisitos Verde: transcrição (09/12)

> Transcrição automática do Google Meet; pode conter erros. Ata: [[2026-12-09 - Alinhamento Requisitos Verde]].

### **00:02:36**

**CAMILA MAURA MOREIRA DA SILVA:** Bom dia. Podemos ir começando não vai conseguir entrar. Não sei se o Gustavo aí da parte de vocês ou vão entrar também, mas aqui do nosso lado já estamos. Ha.

**Thaiana Lima:** Eh, o Gustavo avisou que se precisar pode chamar paraa reunião, mas a princípio ele não entra se não for chamado necessário e a gente pode começar. Deixa eu só sonhar com vocês. Começando por um tum simples. Como a gente ainda vai mexendo na pauta do dia, aqueles alertas que a gente conversou do prontuário, que vão também ser exibidos na pauta do dia, a gente colocou de uma forma simples, que é esse ícone aqui. Se existir pelo menos um alerta, vai aparecer perto do nome da pessoa esse triangulozinho aqui e a pessoa clica. A gente só vai trocar isso aqui para um modal, tá? Que é mais fácil de da gente desenvolver. Agora, como a gente já vai mexer na pauta, depois a gente pode pensar uma forma melhor, mas só para ficar mais simples, eh, a gente coloca isso no modal.

### **00:04:08**

**Thaiana Lima:** Então, quando a pessoa clicar, ele vai conseguir ver todos os alertas e ter a opção de ir pro prontuário ver o completo. E aqui a gente autorou a regra também de como exibir. Então, um alerta que é puramente da pessoa, vai ficar sempre aparecendo em todas as linhas que a pessoa tá, em todos os órgãos. aqueles alertas que a gente colocou relacionado com um órgão, ele só vai aparecer se eu estiver vendo a pauta da eh daquele órgão, né? Então, só se esse agendamento for para o órgão tal ou o encammento já estiver incluído, né, no órgão tal. e os usuários, né, que é é um nível um pouquinho mais complicado. A gente colocou acho que foi impedimento, a suspeção, né, por usuário. Então, o usuário da Defensoria eh teria que estar lotado no órgão da pauta. Então, está criando as complexidades assim de verificação na lista, né? Então, quando ele está aqui, Maria Aparecida, ele vai ver, estão na pauta da primeira defensoria, eh, na primeira DP da família e vai olhar se um dos usuários lotados nessa primeira DP tem eh um alerta registrado para Maria Aparecida.

### **00:05:19**

**Thaiana Lima:** Se tiver, aí vai aparecer aqui, tá? Então, a gente tem três níveis aí de verificação, só da pessoa, do usuário, do usuário do órgão ou do próprio órgão, tá? Fica um pouquinho mais complicado do que a gente tinha antes, mas vai ficar aqui completo. E a pessoa clica, consegue ver o modal com as informações aqui na justificativa, qual foi, qual foi a data, quem incluiu e de qualquer forma ela pode ir lá para prontuário ver os dados completos e ou remover ou colocar alguma coisa, tá bom? E quando a gente pensar na pauta responsiva, a gente pode melhorar eh essa visualização, esse ícone e tudo mais. Que eu tô entendendo e só confirmando com vocês, tô entendendo que isso aqui precisa subir antes, né? Tanto que a gente tá correndo um pouquinho para colocar isso no sprint para com prioridade aí do deploy que ele não vai esperar a a pauta responsiva, ela vai subir sozinha. Certo? Tudo bem?

**ANDERSON MARINOVIC:** Tudo bem?

**Thaiana Lima:** Sim.

**ANDERSON MARINOVIC:** Sim, tudo bem?

**Thaiana Lima:** Beleza? Então sou vou botar lá como validado.

### **00:06:29**

**Thaiana Lima:** Essa aqui de eh tava marcada, eu acho. Beleza? Então a gente vai fazer as dois. Uma iso de registrar os alertas com aqueles eh essas adaptações que eu falei na inclusão e mais a iso de exibir, né? Falta do dia. Então e da CRC, né? São três exibições, lembrando, vai exibir no prontuário, vai exibir na pauta do dia e Felipe pediu também para exibir na lista de agendamentos da CRC. Eh, então da próxima questão, esse a gente tinha falado um tempo atrás sobre acho que foi que trouxe tá aí. sobre aqueles órgãos que ficam eh configurados pro desmembramento, né? Eles são inativados em um determinado momento na CI, mas eles ficam no verde até o o desmembramento ser efetivado. E é o desmembramento aí e e me confirma é o desmembramento. Aí eu não tá, né? Não consigo entrar. Acho que talvez o pessoal do suporte sa que inativa de fato esse órgão verde. Então tem um um tempinho aí que essa pessoa f que esse órgão fica ativo no verde e a ideia é que ele não receba encaminhamentos, né, de pessoas, encaminhamentos de de caso e tudo mais para ele, porque ele não vai trabalhar mais ali.

### **00:07:59**

**Thaiana Lima:** Eh, e aí eu tava até conversando com o Rafael sobre as intimações, né, para não chegar intimação nesse nesse órgão. Não sei se o Rafael chegou conversar alguma coisa com vocês, que eu acho que a, não sei se o Yann Naylor Francisco, alguém do suporte, tinha falado com ele sobre isso, mas a gente precisava alterar o desmembramento em si e talvez a carga diária, porque são os dois lugares que a gente percebe que o órgão foi inativado para talvez não eh eh não colocar esse órgão, nenhum apeiamento, depara de órgão TJ com órgão defensoria e remover se ele já tiver Então, imagina que o desmembramento foi efetivado, o órgão A passou a ser inativo, só que ele estava mapeado para atender alguns órgãos do TJ ainda. Então a ideia é que aí talvez um pouco drática, mas é que a gente remova esse órgão dos mapeamentos caso ele ainda, né, esteja no verde. Mesma coisa na carga de área. Se a carga de área receber do se que aquele órgão foi inativado, ele ainda tiver em algum apeamento, ele também seria removido. Entenderam?

### **00:09:18**

**Thaiana Lima:** o o problema, o contexto.

**JHONY DE PAULA BOTELHO:** Bom dia, pessoal. Eu entendi, Thaiana, né? É, foi o caso recente de três dias,

**Thaiana Lima:** Acho que foi.

**JHONY DE PAULA BOTELHO:** né? No caso, o órgão foi inativado, mas continuou o mapeamento. E pelo que eu entendi, acho que eu cheguei até falar com o Rafael, mas a nossa carga não remove mapeamento, ela só adiciona. Então, e o órgão responsável pela distribuição continuava sendo o órgão que já foi inativado. Foi por isso essa mudança.

**Thaiana Lima:** Isso aí. Se a gente quando receber da carga diária que o órgão esteja nativado, a gente vai olhar se ele tá em algum desmembramento. Se tiver, OK. Mas se não tiver, a gente pode remover do mapeamento. E durante mais uma consequência do da do desmembramento, seria essa verificação, se o órgão tá em algum mapeamento e retirar, que aí os os as novas ações que olhem pro mapeamento já vão olhar, né, pro órgão que ficou, não pro órgão que que tava lá.

### **00:10:26**

**Thaiana Lima:** talvez passar um eh uma olhada no passivo, né, Jhony?

**JHONY DE PAULA BOTELHO:** É, eu acho que tem o passivo dos outros, porque a gente nunca tratou isso,

**Thaiana Lima:** Isso.

**JHONY DE PAULA BOTELHO:** mas

**Thaiana Lima:** Acho que são são duas coisas, né? um passivo no que tem hoje e ajustar esses pontos de entrada paraa gente eh parar de de incluir e remover caso o álvado.

**JHONY DE PAULA BOTELHO:** isso.

**Thaiana Lima:** E aí consequência disso, todos os lugares que olham o mapeamento de órgão processo como órgão defensoria, né? Eh, desde o aplicativo Hbot, tudo que faz encaminhamento de processo, eh, distribuição depois do caso, que ele também olha o mapeamento para saber qual hora vai. intimação. Eh, ele é ele é bem espalhado, né? O verde.

**JHONY DE PAULA BOTELHO:** Sim.

**Thaiana Lima:** Nenhuma dessas ações vai considerar mais esse órgão,

**JHONY DE PAULA BOTELHO:** Defende.

**Thaiana Lima:** certo? Eh, agora voltando sobre os órgãos, os órgãos naquela problema que o Dr. Anderson trouxe do órgão se identificar como destinatário da intimação, eh, eu escrevi algumas coisas, tem alguns umas counhas de protótipo pra gente eh discutir se é aquela forma mesmo, tirar algumas dúvidas, né?

### **00:11:52**

**Thaiana Lima:** Porque é uma mudança considerável. né? Não é um requisito tão tão simples assim. Eu entendo que são casos muito específicos, que pode acontecer pouco, mas quando acontecer talvez o problema seja grande, né? que justifique eh esse conjunto. Mas vou mostrar aqui para vocês. Vou tirar algumas vou tirar algumas dúvidas aqui. Aí eu posso pro protótipo. Primeiro que a gente já tinha definido que dois perfis vão poder fazer essas alterações, né? dizer que eu vou atender, eu vou receber intimações do processo X com a parte Y, que é o administrador do órgão e o operador de comunicações. Segundo que vai ser sempre a partir de um caso, princípio, então se alguma algum processo que a pessoa não tenha caso ainda, ela vai ter que criar um caso para poder fazer isso. É, a gente não tinha definido se as outras, os outros perfis, um servidor, estagiário, né, um atendente, a gente tá misturando perfil com cargo, mas seus outros perfis vão poder visualizar essas informações, ainda que não possam alterar. Então, o botãozinho novo que a gente vai colocar, no caso, eh, vai ficar visível para esses outros perfis ele poder clicar e enxergar o modal com as informações sem alteração.

### **00:13:20**

**ANDERSON MARINOVIC:** Olha, Taiana, eu acho que legal porque se, por exemplo, tiver algum erro na intimação, a pessoa que poder olhar lá, qualquer um olhar, vai entender o por que deu o erro. Então, facilita, eu acho, tá? E aí na hora dele tentar editar pode ter uma, sei lá, uma explicação somente, eu não sei como que a gente faz quando tem alguma coisa privativa de determinado perfil e outro consegue olhar. Tem alguma explicação que tá travado lá?

**Thaiana Lima:** Maria, tem situações que a gente só oculta e tem situações que a gente quer dizer a justificativa. Então fica lá um aviso,

**ANDERSON MARINOVIC:** Seria legal uma visualmente perfil com tal poder.

**Thaiana Lima:** tá? E aí ele vai e entra em contato com a pessoa, né?

**ANDERSON MARINOVIC:** O que você falou é exatamente isso, tá? Não são muitos, eu acredito, tá? Mas tem alguns muito sensíveis, tá? Por isso que é uma funcionalidade, apesar de complicada, importante, tá? E aí assim vai ficar aberta para qualquer órgão, mesmo aqueles ordinários. Mas isso foi pensando nos casos extraordinários, né?

### **00:14:21**

**ANDERSON MARINOVIC:** Porque o exemplo que a COCIV me deu,

**Thaiana Lima:** Mhm.

**ANDERSON MARINOVIC:** a coordenação cível me deu lá, que tem ações são muito importantes, que a intimação não tava chegando e o coleguinha lá não apertava o botão do aqui por engano, apesar de orientado, tá? Orientado pelo telefone, orientado, né, pelos nossos informativos.

**Thaiana Lima:** Sim, é o busca mais ativa,

**ANDERSON MARINOVIC:** O su é exatamente.

**Thaiana Lima:** né? Beleza? Então basta ele criar o caso para aquele processo e qualquer órgão que fizer isso vai conseguir. Eh, então aqui a gente tinha colocado também, né? O que que ele vai precisar colocar quando ele for informar? O órgão, aí é obrigatório ser o órgão dele que esteja no caso. O processo vai vir do caso, não tem como ele mudar. E a parte do processo, a princípio obrigatório, uma pessoa, né? A gente já vai falar de como achar essa parte. Eh, fiquei na dúvida se precisa de alguma justificativa, já que esse log vai ser exibido, a gente vai exibir o histórico se se ele precisa justificar de alguma forma ou não.

### **00:15:24**

**Thaiana Lima:** Basta dizer que eu vou atuar,

**ANDERSON MARINOVIC:** Acho que não precisa justificar não. M.

**Thaiana Lima:** tá? Princípio eu coloquei dados básicos do caso do do assunto a minha instância que geralmente a gente coloca quando busca um caso, né, para ele identificar do que ele tá falando. Acho que não precisa de mais nada. E aí aqui é a outra opção. Vou passar pro próximo, então pra gente ter uma ideia. Deixa eu ver se eu consigo consigo dar um zoom aqui. É rascuno, tá gente? Eh, então imagina você tá no caso processual, tem lá um botão que o nome tá tá meio grande ainda, né? A gente tava pensando em destinatário da intimação, alguma coisa assim, só que ali tá um pouquinho grande. Vamos pensar em outro, talvez outro nome. Eh, e aí quando ele acessa essa opção, a gente vai abrir uma tela ou um modal, tá? Que só para lembrar as informações do caso. E ele vem com os direcionamentos que já existem, tá? Então, vou mostrar aqui que a primeira que tá feitiço, primeiro EDP eh já tá pela parte Maria, que a parte Maria representada pela Defensoria lá no processo e foi cadastado pela Ana no dia tal.

### **00:16:39**

**Thaiana Lima:** E aqui o João também já tá

**ANDERSON MARINOVIC:** É isso daí só aqueles que foram cadastrados através desse botão aí, dessa funcionalidade.

**Thaiana Lima:** isso. Isso só dessa funcionalidade porque pode acontecer do mesmo processo,

**ANDERSON MARINOVIC:** Что?

**Thaiana Lima:** né? A Maria tá em um caso com a primeira DP e o João tá no outro caso com a segunda DP. Mas aqui eu vou trazer a informação que o João tá lá no outro órgão para ele saber, tá? Mas é só realmente os manuais, as indicações por esses botões.

**ANDERSON MARINOVIC:** Perfeito,

**Thaiana Lima:** Pode ser que não seja desse caso,

**ANDERSON MARINOVIC:** perfeito,

**Thaiana Lima:** porque o processo pode estar em mais de um caso.

**ANDERSON MARINOVIC:** perfeito.

**Thaiana Lima:** E aí tem ou datora que cadastrou, ele tem a opção de remover, né, ou trocar. Não, eu trabalho na primeira e segunda DP. Essa aqui, na verdade, cadastraram errado. Vou trocar aqui para a segunda DP. Aí vai conseguir. Opa. E aí ele vai conseguir trocar aqui, mantenha aqui a Maria que eu tô falando, trocou paraa segunda DP, então ele troca entre os órgãos dele ou ele remove, tá?

### **00:17:44**

**Thaiana Lima:** O novo direcionamento que ele vai ou tá vazio ou então ele vai pegar outra parte, ele vai conseguir eh dizer qual órgão que ele quer. Vai, a gente vai mostrar aqui, ó, Maria João já tá cadastrada. Eu posso? eh colocar outra pessoa, né, ou a pessoa não consta aqui. Então, que era o problema que a gente tava em processos ou gelosos e faz esse inquérito por processo que a gente não consiga recuperar as partes pelo pelo MNI, a gente ficou, né, meio trabalho em como fazer. Então, primeira pergunta aqui, eu realmente posso roubar, vamos dizer assim, eh, de um outro órgão? Perceba aqui? Eu falei: "Tá, Maria da Silva". falou: "Não, eu que quero defender a Maria, ó, mas eu eu posso vir aqui e trocar pro meu órgão e roubar ela

**ANDERSON MARINOVIC:** Então, olha só, eu acho que pode tá, porque pode ter sido algum erro e a pessoa percebeu e e aí vai ficar registrado, né? Vai ter como é,

**Thaiana Lima:** vai ficar é de outro órgão mesmo,

**ANDERSON MARINOVIC:** então tá aí.

### **00:18:50**

**Thaiana Lima:** né?

**ANDERSON MARINOVIC:** Acho que quando for roubar a gente pode voltar à ideia da justificativa. Não,

**Thaiana Lima:** Ah, tá.

**ANDERSON MARINOVIC:** só é só quando for roubado, né? Roubado,

**Thaiana Lima:** Tá bom,

**ANDERSON MARINOVIC:** né? eh roubado.

**Thaiana Lima:** beleza. Eh,

**ANDERSON MARINOVIC:** É possível tens nisso.

**Thaiana Lima:** sim, sim,

**ANDERSON MARINOVIC:** Eh,

**Thaiana Lima:** tá tranquilo.

**ANDERSON MARINOVIC:** eh, não caso normal, porque aí a gente tá criando mais um passo, mais uma dificuldade, mas para poder eh roubar o assistido aí,

**Thaiana Lima:** Uhum.

**ANDERSON MARINOVIC:** aí acho que sim, seria legal ter uma justificativa, sabe? Cadastrado errado, por exemplo. Pode deixar livre até a justificativa. Não,

**Thaiana Lima:** Sim. Texto livre.

**ANDERSON MARINOVIC:** tá bom.

**Thaiana Lima:** obrigatório, mas liga,

**ANDERSON MARINOVIC:** Perfeito.

**Thaiana Lima:** tá? Em condições normais, ele vai aqui, a gente lista as partes do processo, a gente pode melhorar isso aqui, dizer que é um token real, né? Que que tá simples. Eh, tem aqui um documento representante. Aí eu posso selecionar aqui que eu vou representar e o banco nesse processo e salvar.

### **00:19:49**

**Thaiana Lima:** Opa, peguei pessoal. Ah, deixa eu tirar alguém aqui. Vou ver a Maria que eu esqueci de colocar a roubar aqui. Aí tá com esqueci de botar o órgão. Pronto. Tá. Talvez se órgão mais próximo lá. Aí ele vai incluir, vai aparecer aqui quem foi, a data e hora e e pronto. Aí ele vai poder ter acesso. A partir daqui, a próxima intimação que chegar lá na rotina, ela vai olhar a primeira coisa, existe algum direcionamento de órgão para esse processo, para essa parte? existe, não olhe para nenhuma outra regra de rotina, vai para esse e esse caso, né, já tá vinculado com o caso. Eh, e tudo isso vale para PJE, é proxeu, não vale para DCP.

**ANDERSON MARINOVIC:** Exatamente. É isso aí.

**Thaiana Lima:** Aqui embaixo a gente exibe eh as partes do processo que esse aqui pode est caso seja o primeiro, né? A gente sempre exibe as partes do processo com um histórico aqui. Ainda não vi direitinho histórico, mas a gente a gente eu colocaria aqui eh toda todo mundo,

### **00:21:08**

**ANDERSON MARINOVIC:** Eu

**Thaiana Lima:** né, que já colocou algum direcionamento, mesmo que já esteja inativo, né, que tem botado a teor de inclusão e de remoção aqui. E qual foi o órgão?

**ANDERSON MARINOVIC:** tô vendo esse negócio de eh exibir a regra. Acho que foi até um pedido do Ian, né, pra gente colocar isso em todas as intimações, porque às vezes a gente olha a intimação que foi errada e não sabe bem o por errada.

**Thaiana Lima:** É, essa aqui eh, na verdade é para tá lá no intimações do caso, na distribuição de intimação, né? Não é não é nem daqui.

**ANDERSON MARINOVIC:** É,

**Thaiana Lima:** Aqui a única regra para chegar aqui é essa manual,

**ANDERSON MARINOVIC:** J. Sim. A assim,

**Thaiana Lima:** não vai variar.

**ANDERSON MARINOVIC:** é, não é, é só, eu sei que não é daqui essa questão,

**Thaiana Lima:** Uhum.

**ANDERSON MARINOVIC:** mas acho que seria legal ter esse a regra aplicada para outras intimações pra gente

**Thaiana Lima:** M.

**ANDERSON MARINOVIC:** entender. O Yann pegou um dado com vocês muito legal da quantidade de intimações distribuídas automaticamente, tá em 80 e poucos por e quantidade redistribuída, que deu 4%, sei lá, n?

### **00:22:12**

**ANDERSON MARINOVIC:** Então, essas 4% que a gente tem que trabalhar em cima para uma boa parte ali mais da metade parece que é erro manual, mas uma parte é erro nas nossas regras. Aí a gente podia trabalhar sabendo qual regra foi aplicada, né? A gente pode parar para olhar e, opa, pera aí, essa regra aqui a gente tem que dar uma melhorada para diminuir. 4% é um número bem pequeno, né, de erro, mas mesmo assim acho que dá para diminuir um pouco.

**Thaiana Lima:** no volume que chega, né?

**ANDERSON MARINOVIC:** É,

**Thaiana Lima:** Faz diferença.

**ANDERSON MARINOVIC:** exatamente. Ah, nossa. E aí se diminuir fica, obviamente vai ficar melhor ainda.

**Thaiana Lima:** Uhum.

**ANDERSON MARINOVIC:** Já tá bom, pode melhorar.

**Thaiana Lima:** Tem, a gente tem dois lugares, talvez para colocar isso lá na caixa de intimação. A gente tem um botão de mostrar a distribuição da caixa de intimação que tem todo o log do vai em volta dela ali. Pode ser um lugar que o órgão consegue enxergar. Não sei se na caixa da Mariana também. E aqui também pode aqui que eu não tô vendo intimação, já tô vendo parte do processo, né?

### **00:23:09**

**Thaiana Lima:** Então tem que ser lá no lugar que eu vejo a intimação. Mas eu preciso primeiro que o Rafael eh guarde qual foi a regra. Não sei se ele guarda hoje, tem que conversar com ele para poder exibir,

**ANDERSON MARINOVIC:** Sì. Sì.

**Thaiana Lima:** né? Isso. Então acho que o básico é esse aqui. Aí vem eh vem os problemas, né? naquela situação, deixa eu botar aqui do direcionamento de novo, em que eu não tenho a parte por todos aqueles motivos que a gente falou do dois, especificamente, teria uma opção aqui de não consta, então é tipo não é essa pessoa. E aí eu botei três opções aqui, Defensoria Pública para pessoal não ter que digitar, procurar catal defensoria, botarão Defensoria Pública, eh um CP P. ou um CNPJ, porque pode ser uma pessoa física, uma pessoa jurídica. E aí ele vai me dizer aqui um número do CPF, um número do CNPJ, só que eu não tenho como validar isso aqui porque não não tá eh no processo e pode estar no caso, pode estar no caso, a pode colocar aqui uma uma facilidade de escolher personagens do caso, mas aí fico dependendo de uma confirmação que é saber se a intimação de fato vem com a identificação da pessoa, mesmo sem a parte estar no processo.

### **00:24:31**

**Thaiana Lima:** pela Meni, entendeu? Porque se a gente recebe pelo Meni um processo vazio sem partes, quem garante que aquela intimação vai vir com uma parte?

**ANDERSON MARINOVIC:** É, se não dá para saber a não se olhando, né, as intimações que veio.

**Thaiana Lima:** Eh,

**ANDERSON MARINOVIC:** Acho que processo sigiloso que é o problema, eu acho, acho que tem alguns processos de violência doméstica também que eles não colocam o nome e o endereço da vítima, da mulher geralmente, tá? Então assim, acho que só olhando os processos aí,

**Thaiana Lima:** pois eu pedi pro Yann. Ele tá, ele ele tá tentando pegar alguns exemplos reais lá com o pessoal pra

**ANDERSON MARINOVIC:** é de qualquer forma isso aí acho que a exceção,

**Thaiana Lima:** gente verificar.

**ANDERSON MARINOVIC:** né? A regra vem a parte, mas aí você já tá pensando ali em resolver esse problema quando não vem. Então tá ótimo. Ô Taiana, é isso aí. Aí não tem como,

**Thaiana Lima:** É.

**ANDERSON MARINOVIC:** não tem como, não tem como a gente autenticar, né? Se validar, né? Isso daí, mas vai ficar lá registrado.

### **00:25:24**

**ANDERSON MARINOVIC:** Aí se no futuro a gente perceber que tá tendo algum problema aí as pessoas reclamarem, a gente para e volta e e vê o que que é possível melhorar. Tem que ver como que vem a intimação nesses casos sigilosos aí, não que que vem no MNI, né?

**Thaiana Lima:** Que que vai menir?

**ANDERSON MARINOVIC:** É,

**Thaiana Lima:** Eu vou botar um aviso aqui, talvez bem claro, porque pode ser que a pessoa reclame depois eu botei o CPF, mas a intimação não veio, então não tinha o que comparar.

**ANDERSON MARINOVIC:** é, faz tempo.

**Thaiana Lima:** Como é que eu vou bater,

**ANDERSON MARINOVIC:** O o o aviso é legal que evita esse estresse,

**Thaiana Lima:** né?

**ANDERSON MARINOVIC:** né? p\*\*\*\*, tudo bem, ó,

**Thaiana Lima:** É,

**ANDERSON MARINOVIC:** a gente não vai ter como validar isso porque não veio do não veio do TJ informação, né? Só que aí essas o nome das partes, só para lembrar, isso é o que vem do TJ, né?

**Thaiana Lima:** esse aqui é o que vem do TJ,

**ANDERSON MARINOVIC:** É, não é o personagem do caso que a gente conversou lá na última vez, semana passada.

### **00:26:10**

**Thaiana Lima:** não é?

**ANDERSON MARINOVIC:** E se a gente colocasse ali forma quem é a parte e baixasse ali as partes do caso, porque o cara vai ter que criar o caso para poder acessar esse esse menu aí,

**Thaiana Lima:** Vai ter que ir a casa.

**ANDERSON MARINOVIC:** essa funcionalidade. Aí quando ele cria o caso,

**Thaiana Lima:** Uhum.

**ANDERSON MARINOVIC:** ele é obrigado a informar uma parte

**Thaiana Lima:** Posso colocar aqui, mas é como opção ou ou como substituição?

**ANDERSON MARINOVIC:** mais uma opção, talvez. Acho que mais uma mais como uma opção, porque é isso que o cara criou o caso, tá? criou o caso,

**Thaiana Lima:** Угу.

**ANDERSON MARINOVIC:** ele formou a parte e a parte tá no caso. Então assim, ah, não consegui do TJ, mas tá lá no caso. Mas aí também tem o aviso também, porque isso não garante que a gente vai conseguir identificar no MNI que aquela intimação, se não vier o nome da parte, que é para aquela parte, né? Yeah.

**Thaiana Lima:** É, e aqui eu tava botando identificador meio CPF e CNPJ. Nem coloquei como nome, porque o nome ainda é mais fraco, né, da pessoa escrever eh de segurança para ele poder escrever errado.

### **00:27:10**

**ANDERSON MARINOVIC:** É, eu deixaria também uma opção aí igualzinho, tá aí, mas assim, é parte do caso, tá?

**Thaiana Lima:** Tá.

**ANDERSON MARINOVIC:** Que aí você tocaria uma umas uma bolinha ali também com o nome da o nome ou sei lá,

**Thaiana Lima:** Uhum.

**ANDERSON MARINOVIC:** com personagem do car.

**Thaiana Lima:** Sim. Uma. Uhum. Tá bom.

**ANDERSON MARINOVIC:** É assim, é só, mas assim, mesmo assim um aviso que, né, não sei lá como que seria esse aviso, mas que não é uma não é o a parte não foi informada pelo, né, pela integração do TJ, que não é não é 100% garantido que vai vincular a intimação nesse caso aqui embaixo, né? Eu não sei como que você pensou nesse aviso.

**Thaiana Lima:** Sim. É, eu nunca fiz o texto, mas eu pensei em algo deixar bem claro em que a parte informada pode não vir identificada na intimação e aí a gente não conseguiria direcionar,

**ANDERSON MARINOVIC:** Ótimo.

**Thaiana Lima:** né? E aqui eu tinha deixado um um uma diferença, tentar colocar alguma diferença para saber que essa pessoa não veio do processo, que ela foi incluída manualmente naquela sessão lá do do não consta, tá?

### **00:28:25**

**Thaiana Lima:** Então, talvez deixasse um pouquinho mais genérico. Eh, beleza. Aí que histórico já falei, OK? E quando for então um outro outro usuário que não seja administrador de órgão ou operador de comunicações, ele vai ter acesso à listagem, ele não vai conseguir ter ação nenhuma aqui. Eh, falta só histórico e e mas o histórico ele vai poder, né? Então ele vê listagem e vê o histórico, vê o que tá ativo hoje e vê o histórico. Eh, a outra questão, essa foi essa a questão da rotina. Então, já já falamos. E a outra dúvida que eu fiquei é se o usuário pode ficar um pouco perdido nas intimações que nos direcionamentos que que ele cadastrou, porque isso aqui vai ficar espalhado nos casos, né? Lembro que eu tô em um aqui, eu tô em um caso. Então, a outra da com outro elemento que eu pensei, tem talvez em um um dos dois lugares, um dos dois, eh, primeiro que a gente podia colocar isso no órgão, sabe? Quando a gente tá no menu órgão, já existe.

### **00:29:42**

**Thaiana Lima:** A gente podia aproveitar por aqui, ó. menu órgão. Ele pode buscar o órgão dele. Só para ver aqui, e a gente já tem aqui informações do órgão. Poderia facilitar se tivesse aqui mais uma abinha e que mostrasse os os só os só desse órgão específico que eu busquei os destinatários de estimação que ele colocou. Então aqui ele vai conseguir ver que tem três processos e que ele se colocou como destinário em três casos diferentes para cada parte aqui fica mais fácil dele remover ou ele acessar o caso. Não sei se é se é necessário assim, mas eh só fiquei com medo dele se perder depois ele não saber que que ele já cadastrou porque tá espalhado em vários casos.

**ANDERSON MARINOVIC:** É, fica ótimo assim ter uma controle, né? Eu achei muito bom.

**Thaiana Lima:** É isso. E por últimos impactos, né, a gente tem impacto disso aqui em algum manter consistência, na verdade. É, então lá, eu tô assumindo então que isso aqui é uma regra forte, né, que vai passar lá as regras de intimação.

### **00:31:22**

**Thaiana Lima:** Quando eu tentar cancelar ou encerrar um caso e existir essa configuração ali, eu posso fazer essa ação com o caso.

**ANDERSON MARINOVIC:** Eu

**Thaiana Lima:** Se eu puder, eu vou automaticamente apagar, eu vou avisar. Olha, você tem aqui uma configuração de destinatá.

**ANDERSON MARINOVIC:** acho, eu acho legal avisar, né? Impedir completamente, não, mas avisar. E aí ele tem que confirmar porque vai excluir, né? Eu acho que vai, se o cara excluiu o caso, né? Excluiu o caso ou desvinculou do caso, não tem porque continuar mandando intimação para lá, né?

**Thaiana Lima:** Isso,

**ANDERSON MARINOVIC:** assim, avisar, acho que não deixar seguir, se não remover a a intimação. só só pode eh desvincular ou excluir o caso,

**Thaiana Lima:** tá?

**ANDERSON MARINOVIC:** sei lá, se remover um direcionamento da intimação.

**Thaiana Lima:** Uhum. Beleza. Quando o órgão for inativado, tá falando essa questão de inativar órgão, seja pelo desmembramento, por alguma outra questão, o órgão foi inativado e ele tá aqui. Isso não é uma uma decisão do usuário, é algo automático que acontece em consequência de outra ação.

### **00:32:37**

**Thaiana Lima:** Automaticamente a gente também remove.

**ANDERSON MARINOVIC:** É, olha só. Aí quando é inativado, cria o novo, tá? Aí em tese poderia já encaminhar pro novo órgão. Não tem algumas regras desse, não tem? algumas essa parte de extinção de órgão dá dá uma dor de cabeça, né? O pessoal, esse exemplo Acho que foi o que o Johnny citou mais cedo de Três Rios,

**Thaiana Lima:** Eh Так.

**ANDERSON MARINOVIC:** né? Eu sei que deu bastante ruído aqui, principalmente com o suporte. Aí eu chegou para mim também, mas eu imagino que o suporte deve ter escutado mais, tá? O quando é extinto um órgão, tá? Esse órgão geralmente é substituído por outro, né? O problema é quando é substituído por outros dois órgãos e aí há uma divisão, né? Aí a gente teria realmente que pensar o que fazer com essa intimação, né? Se apaga ou se a gente consegue pelo final do processo, pelas regras de divisão, se consegue já encaminhar pro órgão certo, entendeu?

**Thaiana Lima:** Sim.

**ANDERSON MARINOVIC:** Porque é porque geralmente quando é extinto, vamos supor que um um tá sendo extinto para criar dois.

### **00:33:49**

**ANDERSON MARINOVIC:** Aí deve ter alguma regra falando: "Olha, agora vão ter dois,

**Thaiana Lima:** Eu

**ANDERSON MARINOVIC:** vai ser dividido por final. Primeiro é para ou ímpar, sei lá, tanto faz. Deve ter alguma divisão assim ou não, tá? Ou se autor,

**Thaiana Lima:** eu não eu não trabalhei no debramento,

**ANDERSON MARINOVIC:** ó.

**Thaiana Lima:** mas eu sei que na verdade são várias regras, tem várias várias regrinhas que colocam ali que vão decidir eh para onde vai cada coisa que tava naquele órgão. Eu acho que tem regra para saber para onde vai o caso. Na hora de dividir os casos que aquele órgão tem, né, entre os outros dois. Talvez ele possa seguir a regra de para onde foi o caso,

**ANDERSON MARINOVIC:** Isso. Aš.

**Thaiana Lima:** já que a gente tá sempre atrelando a ter um caso obrigatoriamente, por onde foi o caso, a gente pega aquele órgão que recebeu e e troca aqui.

**ANDERSON MARINOVIC:** É o Johnny, é o Johnny concordou. É bem pensado, tá? Nossa, tem que pensar em tudo, né? Realmente é um detalhe que mas tem aí uma funcionalidade nova que pode impactar realmente quando houver extinção, criação, sei lá, desmembramento de órgãos.

### **00:34:47**

**ANDERSON MARINOVIC:** E se a gente não pensar nisso agora, a gente vai ter problema no próximo desmembramento, né? Foi bem,

**Thaiana Lima:** É que o caso vai para um lugar e a intimação vai ficar pr contigo.

**ANDERSON MARINOVIC:** bem, é bem pensado. Aí a pessoa pode ficar p\*\*\*, ah, pô, já tinha cadastrado e a intimação não veio para mim, né? Não foi porque o órgão foi extinto. Tudo bem, mas se a gente conseguir automatizar isso, melhor ainda.

**Thaiana Lima:** Beleza. Existe alguma problemática nisso nesse requisito todo? Quando o processo é migrado de MNI,

**ANDERSON MARINOVIC:** Não vejo problema nenhum, tá? Eh, vai ser,

**Thaiana Lima:** continuo mantendo tudo,

**ANDERSON MARINOVIC:** é, acho que vai ser mais do PJE pro pro EPROC, né? Porque no DCP nem vai entrar nessa história, né? Tipo assim, do PJE pro EPROC mantém.

**Thaiana Lima:** tá? Tudo se mantém.

**ANDERSON MARINOVIC:** Eu não sei, eh, eu não sei como é a intimação, se muda alguma coisa, sei lá, se o Mini muda, se vai mudar o padrão, né? Mas se dá para pegar os dados, se o número do processo, se o número do processo mantém o mesmo, né?

### **00:35:54**

**ANDERSON MARINOVIC:** a parte também.

**Thaiana Lima:** Eh,

**ANDERSON MARINOVIC:** Então acho que dá, mas não muda nada. Muda lá que eu digo Se mudou o MNI,

**Thaiana Lima:** Uhum.

**ANDERSON MARINOVIC:** não tem que alterar nada aqui.

**Thaiana Lima:** Vou conversar com a Taita que trabalhou mais na migração, para saber o que que acontece com o caso, né? Porque eh no no verde um processo eh não é só identificado pelo número, também tem o meni e tudo mais. Então pode ser que sejam tipo dois dois processos diferentes com o mesmo número. Um tava PJE, o outro tá EPROC porque foi migrado. E o caso tem que acompanhar. Eu não sei como ficou essa decisão. Vou conversar com ela só para ver se tem algum ajuste na migração para também manter essa consistência aí.

**JHONY DE PAULA BOTELHO:** É realmente estranho, né? Tem até algumas regras de imigração automática de casa. O quê? O verde, olha se já tem um no que aí inimigo cra automaticamente.

**Thaiana Lima:** o caso troca de de apontamento do processo PJ para PROC.

### **00:36:48**

**JHONY DE PAULA BOTELHO:** Isso.

**Thaiana Lima:** E é, mas aí se a gente vincular isso aqui com o processo PJE, a gente vai perder. Então a gente tem que meio que copiar essa configuração na hora que for fazer a migração.

**JHONY DE PAULA BOTELHO:** É, acho que vai ter que dar uma atualizada nessa parte de migração.

**Thaiana Lima:** É. Beleza. Deixa eu anotar aqui. É isso que que eu que eu comecei falando. Eh, ele altera em vários lugares, né? Um recado que nãoina. Deixa eu ver se eu esqueci de alguma dúvida aqui, mas eu acho que vai cair. Eh, todas que a gente já viu se do caso de fora. Beleza. Vou poder trocar para poder remover. Ah, isso aqui eu fiquei na dúvida se é possível. É possível uma parte que tava lá no processo sendo retornada parar de ser retornada por algum motivo? Que o processo ganhou sigilo, talvez.

**JHONY DE PAULA BOTELHO:** É possível.

**ANDERSON MARINOVIC:** Aí realmente então é possível e assim ô Johnny a o MNI que vem com processo com sigilo, não mostra o nome da parte.

### **00:38:28**

**JHONY DE PAULA BOTELHO:** Não, ela vem ocultada em alguns casos.

**ANDERSON MARINOVIC:** Tá aí nesse caso pode ser que a gente não consiga identificar, né? Porque vai, como que a gente vai identificar? Se a Defensoria tem acesso ao processo, mesmo assim não vem o nome da parte, como que a gente vai conseguir distribuir essa intimação? Se fosse na distribuição manual.

**JHONY DE PAULA BOTELHO:** Isso se a gente fosse removido do processo, se a gente ainda tá, a gente vai conseguir ver as partes. F.

**ANDERSON MARINOVIC:** pelo MNI mesmo.

**JHONY DE PAULA BOTELHO:** Isso

**ANDERSON MARINOVIC:** Aí consegue ver para quem era aquela intimação,

**JHONY DE PAULA BOTELHO:** é aí já eu teria que ver com Rafael porque é a parte de intimação. Você de consulta de processo.

**ANDERSON MARINOVIC:** tá? É porque a questão é vem uma intimação hoje aí o de qual é a parte essa essa intimação tem intimando do autor réu ou segundo autor, segundo réu, sei lá, entendeu? Aí acho que pra gente identificar o o personagem da intimação, é importante a gente ter essa informação que volta à aquele assunto que a gente já falou uns uns três umas três questões atrás, né, processos de lou

### **00:39:34**

**Thaiana Lima:** É, é, não só isso, mas uma vez que ele comece assim, tudo bem, mas também é uma é se a gente já tinha, já tinha Maria, eu já configurei e a Maria parou de aparecer como parte, então vai ficar um pouco estranho. Ela vai est configurada no verde como uma parte que eu represento, mas ela sumiu do MNI porque ganhou o sigilo no processo que não tinha.

**ANDERSON MARINOVIC:** Aí é só para a gente vai ter que confirmar, né? A gente vai ter que confirmar como é que é a intimação como vem no MNI para processos sigilosos que a defensoria está habilitada, né? Não é porque geralmente, né, pelo menos assim, geralmente é bem nem sempre, obviamente, né? sempre, mas geralmente a intimação vem para um processo que já tem a defensoria habilitada em regra, eu acho, acontece exceções, né?

**Thaiana Lima:** É,

**ANDERSON MARINOVIC:** Problemas são os excessores.

**Thaiana Lima:** pois é, a gente vai guardar isso aqui de uma forma apartada, então vai pode ficar um pouco descompassado com o processo. a gente pode ter informação a mais do que vai retornar no na minha, já esteve habilitado.

### **00:40:55**

**Thaiana Lima:** Sim. Eh, acho necessário fazer essa esse mascaramento aqui de de CPF, dado que lá no caso vou poder ver o CPF da outra parte da outra pessoa.

**ANDERSON MARINOVIC:** Acho se tá um pouco mascarado, não atrapalhe nada, né?

**Thaiana Lima:** Beleza. que não fosse o seu assistido, no caso, perdada nesse protótipo e famos e tudo mais. OK. Última pergunta sobre isso é se nessa eu é que eu não tenho um número bonito para buscar aqui. Deixa eu ver nessa página aqui. precisa tá explícito. resultado da parte sem um um número real.

**JHONY DE PAULA BOTELHO:** Isso é uma versão. Deixa eu te mandar um coli um aqui no chat.

**Thaiana Lima:** Nos outros ambientes eu tava com um salo que entrei aqui por por ver de 2k e não leve mais. mais verde aqui. E aqui a gente exibe partes, mas eu fiquei na dúvida se isso é importante e suficiente pra gente exibir aqui que essa parte tá representada com a exceção aí da da intimação ou não precisa isso pros outros órgãos, né?

### **00:42:52**

**Thaiana Lima:** qualquer órgão que buscar o processo, ele precisa saber disso por aqui.

**ANDERSON MARINOVIC:** Bom, não sei. Você acho que precisou

**JHONY DE PAULA BOTELHO:** Aí, nesse caso, teria as mesmas opções de ou só mostrando que tem uma DP vinculada.

**Thaiana Lima:** seria mostrando que tem DP vinculado as opções. Ele teria que ir pro caso para ver.

**JHONY DE PAULA BOTELHO:** Entendi. Mas abriria mais uma mais uma coluna. Como que seria?

**Thaiana Lima:** Acho que nem precisa uma coluna, talvez só uma indicação, tipo a gente colocando para todo dia, uma indicação, quando ele clica, ele vê o que que é. Mas se for muito necessário, porque fiquei na dúvida mesmo dos outros órgãos, né, que fazem essa consulta aqui. A gente tá imaginando agora como vai ser o comportamento do usuário. Tá um pouco difícil de ter certeza. Se vocês também ficaram na dúvida, talvez não seja tão necessário. A gente pode colocar se algum usuário falar: "Ah, eu não consigo ver se se tem alguém aqui ou não".

**ANDERSON MARINOVIC:** Eu não tenho uma opinião formada sobre isso, como para mim tanto faz.

### **00:44:41**

**Thaiana Lima:** Então, gente deixar sem, se surgir necessidade depois a gente coloca.

**ANDERSON MARINOVIC:** Вот.

**Thaiana Lima:** Что? Deixa eu ver aqui. Ah, dos avisos. Eu queria tirar uma dúvida sobre os avisos antes. Deixa eu pegar aqui no táto. Aí talvez Johnny possa ajudar. uma sugestão que o Emerson tinha até falado, acabei não perguntando para vocês. A gente falou na na última reunião sobre o gerenciamento de avisos do suporte, que não seria só suporte queria entrar nessa lista, né? O usuário poderia entrar lá pelo menu ferramentas e recuperar os avisos que ele queira ler, que ele tenha perdido por qualquer outro outro motivo. Ah, tipo, passótipo aqui, deixa eu pegar lá. E e a gente aproveitou a mesma tabela. A gente ficou na dúvida se algumas daquelas colunas fazem sentido ser exibidas para usuário comum. Deixa eu pegar o protótipo aqui. A que tivesse na Figma, acho que é esse aqui. essa tela aqui de avisos, né? Ela faz bastante sentido pro suporte, né?

### **00:47:48**

**Thaiana Lima:** Mas pros usuários comuns, eu não sei se faz sentido saber a vigência, saber qual era o público alvo, eh saber quem foi responsável do suporte. Ha. que criou. Então tem alguns diferenças aqui. Pode ser que que faça sentido, pode ser que não tenha não tenho prejuízo exibir, mas a gente ficou na dúvida se tem algum prejuízo exibir isso aqui, porque a gente tem uma versão aqui do usuário leu lido ou não lido, tá vendo? lido no livro dele, mas continua tendo status, vigência, público alvo. Isso aqui faz sentido pro usuário comum ou é melhor que a gente remova essas duas colunas aqui pelo menos? Que que vocês acham? Não entendi.

**JHONY DE PAULA BOTELHO:** Jo.

**Thaiana Lima:** Camila removeria,

**CAMILA MAURA MOREIRA DA SILVA:** eu acho que eu já ouvi cara.

**Thaiana Lima:** né? público alvo e vigência.

**CAMILA MAURA MOREIRA DA SILVA:** É, a gente teve que fazer uma coisa parecida para reduzir um pouco a quantidade de informação, dar mais espaço na na tela lá no no mar. Eu faria

### **00:48:57**

**Thaiana Lima:** Mais algum?

**JHONY DE PAULA BOTELHO:** Camila, eu só deixaria o público alvo,

**CAMILA MAURA MOREIRA DA SILVA:** fala aí.

**JHONY DE PAULA BOTELHO:** porque o, normalmente o usuário tá lotado em mais de um órgão, né? Pode ser um comunicado do,

**CAMILA MAURA MOREIRA DA SILVA:** Hum.

**JHONY DE PAULA BOTELHO:** não sei, do plantão, que ele também tá lotado, mas ele também é de uma vara.

**CAMILA MAURA MOREIRA DA SILVA:** E o status é é necessário?

**JHONY DE PAULA BOTELHO:** Eu acho que estátu a vigência, eu não sei, mas é porque o estátus e a vigência se completa, né? Então acho que pode deixar só o estado.

**CAMILA MAURA MOREIRA DA SILVA:** também remove a vigência.

**Thaiana Lima:** Elias, só pro público comum, só deixando claro, tá?

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Thaiana Lima:** Eu sei que eu sempre falo isso, mas eu eu vou comentar de novo que a gente tá incluindo mais um eh mais uma opção no ferramentas. Deixa eu aumentar aqui pelo menú verde que tá completa que está quase uma paginação aqui. Eh, e então é até comendo novo, né?

### **00:50:03**

**Thaiana Lima:** Acho que é importante em algum momento a gente consiga parar para reorganizar isso aqui, né? Talvez agrupar algumas coisas para ter muito gerenciamento de modelos. Poderia ter gerenciamento de modelos que abrem uma cascata aqui para outros, gerenciamentos de feriado, não sei quê. Então acho que algumas coisas a gente conseguiria agrupar, né? E reduzir isso aqui até pro usuário. É difícil achar coisas aqui, né?

**JHONY DE PAULA BOTELHO:** Bem difícil.

**Thaiana Lima:** Mas é a gente não para. Eu vou vou incluir mais um aqui com os rencimentos de avisos. Eh, então, todo momento a gente inclui uma coisa e é sempre no geralmente é no ferramentas, né? Então, se vocês acharem que é importante, a gente faz uma proposta de de agrupamento aqui ou se vocês quiserem pensar nisso.

**CAMILA MAURA MOREIRA DA SILVA:** para responsividade quando tiver a nova a um novo header.

**Thaiana Lima:** É

**CAMILA MAURA MOREIRA DA SILVA:** Aí eu acho que não faz sentido. A gente já vai fazer, já vai refazer o negócio,

**Thaiana Lima:** aqui,

**CAMILA MAURA MOREIRA DA SILVA:** senão a gente vai fazer.

### **00:51:13**

**CAMILA MAURA MOREIRA DA SILVA:** Ah, aí, aí,

**Thaiana Lima:** aqui, aqui, porque é porque esse aqui tá curtinho.

**CAMILA MAURA MOREIRA DA SILVA:** aí. Aham.

**Thaiana Lima:** Hum.

**CAMILA MAURA MOREIRA DA SILVA:** Aí não.

**Thaiana Lima:** Se eu entrei em Não,

**CAMILA MAURA MOREIRA DA SILVA:** Aí nesse no antigo eu não sei, não sei se faz sentido mexendo antigo agora.

**Thaiana Lima:** não,

**CAMILA MAURA MOREIRA DA SILVA:** Mexendo novo.

**Thaiana Lima:** no artigo não.

**CAMILA MAURA MOREIRA DA SILVA:** Ah, tá.

**Thaiana Lima:** É porque eu entrei no artigo porque é aqui que o o menu tá completo aqui o menu de ferramentas tá curtinho,

**CAMILA MAURA MOREIRA DA SILVA:** Tá. Entendi, entendi.

**Thaiana Lima:** entendeu? Entendeu? Deixa eu abrir o que o dev mais ele tá com aquela questão do dos menus desatualizados aqui. Aqui em dev tá completo, ó. Pronto. Aqui dá para ver, tá, que ele tem um uma barra de rolagem, vendo essa quantidade aqui.

**CAMILA MAURA MOREIRA DA SILVA:** Mas eu acho que acho que a barra de rolagem tá legal, mas eu acho que se tiver uma proposta de agrupamento para gerenciamento, gerenciar e aí subir itens desse gerenciar porque tem tá exibindo tudo.

### **00:52:10**

**CAMILA MAURA MOREIRA DA SILVA:** Então tudo que é gerenciar é uma coisa só.

**Thaiana Lima:** tá exibindo tudo.

**CAMILA MAURA MOREIRA DA SILVA:** Tudo de tudo que é sei lá, só o gerenciar já é bastante coisa.

**Thaiana Lima:** É bastante coisa. Tem algumas consultas,

**CAMILA MAURA MOREIRA DA SILVA:** Tudo que é configurar é uma coisa só.

**Thaiana Lima:** mas eh mas em geral tem algumas ferramentas, tipo assinador ferramenta l tem listas e tem consultas e tem

**CAMILA MAURA MOREIRA DA SILVA:** Aí é aí

**Thaiana Lima:** gerenciamentos.

**CAMILA MAURA MOREIRA DA SILVA:** não é, eu eu agruparia o que é gerenciar, o que é consultar, o que é eh enfim, faria uma proposta disso daí.

**Thaiana Lima:** Uhum. Beleza. Eu já falei todos os meus tópicos.

**CAMILA MAURA MOREIRA DA SILVA:** Eh, eu acho que antes do pessoal litar outros tópicos, Thaiana, em algum momento a gente já subiu aquela parte de eh exibir lá no prontuário a gratuidade, eh agora a a gente já discutiu, eu acho que foi uma conversa que a gente teve essa semana semana passada aqui interna, já tem iso para para pro registro de quem apaga, de quem eh inclui eh ou altera eh mensagô tô juntando gratuidade com outro assunto de mensagens.

### **00:53:47**

**CAMILA MAURA MOREIRA DA SILVA:** a gente tava falando sobre mensagem gratuidade. Acho que a gente já tá já já avançou bem, já subiu o necessário, já tem lá identificação na pauta e tudo mais. Eh, sobre mensagens, a gente Eh, tinha um bug, tinha um problema que a pessoa do órgão apagava mensagem, acaba acabava pagando pro remetente. Isso foi resolvido. Só que a gente ainda, eu, pelo que levantei aqui, a gente ainda não tem os registros de quem apagou. a gente registo,

**Thaiana Lima:** as mensagens aqui entre órgãos falando Ah.

**CAMILA MAURA MOREIRA DA SILVA:** isso, isso aí. Aí, eh, recentemente entraram em contato comigo para perguntar sobre isso. É, não, não acaba não, não tem aquilo que a gente discutiu na semana passada, não tem uma,

**Thaiana Lima:** que a gente falou de aberta.

**CAMILA MAURA MOREIRA DA SILVA:** não sei se entraria naquela coisa do hã

**Thaiana Lima:** Ah, é a questão da da auditoria que eu tava vendo.

### **00:54:45**

**CAMILA MAURA MOREIRA DA SILVA:** isso eu não sei se isso vai tá dentro, é, não sei se isso vai dar, tá dentro da auditoria das das ações que acontecem dentro do dos

**Thaiana Lima:** Uhum.

**CAMILA MAURA MOREIRA DA SILVA:** sistemas ou se isso é algo que a gente conseguiria exibir de alguma forma desse registro é algum tipo

**Thaiana Lima:** É, vou perguntar pra Talita, que ela tava vendo essa parte se tá incluído lá, porque a exibir do jeito que tá hoje a gente não consegue porque a mensagem quando ela apagada ela soma, tipo, não tem onde e exibir, não tem uma lixeira, né? Aqui uma caixa de de lixeira. Eh, então teria que ou criar tipo aqui lixeira com as últimas exclusões para poder exibir eh ou ficaria só no banco com essa questão auditoria.

**CAMILA MAURA MOREIRA DA SILVA:** Tá, tal qual funciona um e-mail e aí que é apagado a cada, sei lá, 30 dias. Não vejo problema.

**Thaiana Lima:** Isso prefere criar essa

**CAMILA MAURA MOREIRA DA SILVA:** Eu eu assim, não é não tô dizendo que eu prefiro, não tá, tô tô propondo.

### **00:55:53**

**CAMILA MAURA MOREIRA DA SILVA:** Eu acho que resolveria o problema das mensagens hoje, resolveria o problema das mensagens que são apagadas e ninguém sabe quem apagou e se perde a mensagem.

**Thaiana Lima:** é resolveria porque o próprio usuário poderia vir aqui na na caixa da de lixeira e ver se os últimos 30 dias. Aí ele consegue ver que tinha mensagem e quem apagou.

**CAMILA MAURA MOREIRA DA SILVA:** Aham.

**Thaiana Lima:** Isso é diferente da auditoria,

**CAMILA MAURA MOREIRA DA SILVA:** Eu é isso.

**Thaiana Lima:** né? Porque que eu tô fazendo uma opcionalidade de de exibir e tal.

**CAMILA MAURA MOREIRA DA SILVA:** Eu acho que auditoria vai demorar um tanto para sair para a complexidade que vai ser. O mim, eu criaria uma botãozinho aí de lixeira. Eu acho que resolve problema de visibilidade de quem apagou a mensagem que

**Thaiana Lima:** Então, a mensagem não vai ser o o apagar da mensagem hoje vai mudar, né?

**CAMILA MAURA MOREIRA DA SILVA:** Uhum.

**Thaiana Lima:** Eu acho que ela de fato apagava assim,

**JHONY DE PAULA BOTELHO:** M.

**CAMILA MAURA MOREIRA DA SILVA:** Aham.

### **00:56:46**

**Thaiana Lima:** pagou.

**CAMILA MAURA MOREIRA DA SILVA:** Sim.

**Thaiana Lima:** A gente vai, na verdade, fazer um uma exclusão lógica, né? Vamos vai mudar para um status lá apagado. Depois de um tempo, é de fato que eu sumo com ela da do banco.

**JHONY DE PAULA BOTELHO:** Hoje já sima, se eu não me engano,

**Thaiana Lima:** Já é assim,

**JHONY DE PAULA BOTELHO:** ela é lógica, só que a gente não exibe nenhum lugar. Essa ideia da lixeira é boa.

**Thaiana Lima:** tá? Então já facilita.

**CAMILA MAURA MOREIRA DA SILVA:** Tá bem resolvido.

**Thaiana Lima:** E vocês acham 30 dias assim? Tá é muito para essa talinha de lixeira.

**CAMILA MAURA MOREIRA DA SILVA:** Eu daria, eu daria 30 dias padrão. Não sei se o contrário, mas acho que é o acho que não sei, acho que é o padrão do do e-mail mesmo.

**Thaiana Lima:** Ele não pode fazer nada com isso. Ele só pode realmente visualizar.

**CAMILA MAURA MOREIRA DA SILVA:** Aí, aí é uma ação interna aí de entender porque que foi apagado,

**Thaiana Lima:** Beleza.

### **00:57:45**

**CAMILA MAURA MOREIRA DA SILVA:** senão a gente tá reproduzindo o e-mail mesmo.

**Thaiana Lima:** É. Mais alguma questão?

**CAMILA MAURA MOREIRA DA SILVA:** Eh, não, não, não. Só só mais de status de de inos e projetos mesmo de a gente

**Thaiana Lima:** Eu

**CAMILA MAURA MOREIRA DA SILVA:** vai ter uma reunião, não sei se você participa, até nessa sexta-feira sobre o log do verde. Seria bom. Eu não coloquei no convite, mas eu não sei se vocês vão redirecionar pra equipe técnica também. seria bom a equipe técnica participar, porque esse é um projeto que a gente vai priorizar para início do ano, né, dos logs da registro de produtividade da da do vídeo.

**Thaiana Lima:** vou participar.

**CAMILA MAURA MOREIRA DA SILVA:** Bom, seria eu lembro na conversa que a gente teve talvez participasse o Rafael também,

**Thaiana Lima:** Não

**CAMILA MAURA MOREIRA DA SILVA:** mas eu não sei se vocês vão trazer para esta conversa, se vocês vão conversar com ele aí passando internamente,

**Thaiana Lima:** sei.

**CAMILA MAURA MOREIRA DA SILVA:** mas enfim.

### **00:58:44**

**Thaiana Lima:** Vou per Ah, vou perguntar que Gustavo pensou.

**CAMILA MAURA MOREIRA DA SILVA:** No mais, eh, ID Verde, alguma, alguma iso faltante a ser escrita ou um pré-atendimento, alguma iso faltante ser escrita. Eu acho que hoje entrega pré-atendimento e pré atendimento várias com a Talita,

**Thaiana Lima:** Não sei se atualizar se os dois estão com a Talita. Não peguei com ela.

**CAMILA MAURA MOREIRA DA SILVA:** né? Tá tranquilo,

**Thaiana Lima:** É,

**CAMILA MAURA MOREIRA DA SILVA:** tranquilo.

**Thaiana Lima:** de vez quando eu pego umas atualizações com ela, porque vocês vocês perguntam,

**CAMILA MAURA MOREIRA DA SILVA:** Aham.

**Thaiana Lima:** mas desse eu não peguei.

**CAMILA MAURA MOREIRA DA SILVA:** Tranquilo, tranquilo. Tudo bem, falo com ela. da minha parte, eu acho que só tem mais alguma coisa de responsabilidade, a gente tava vendo a caixa de intimações.

**Thaiana Lima:** Não, de responsividade não. A gente deixa eu pegar aqui com vocês para onde que eu botei aqui. A gente fechou que seria a primeira fase, né? eh fechou assim de definição aqui.

### **00:59:58**

**Thaiana Lima:** Tudo isso aqui já tava Ariam essas três últimas aqui que não,

**CAMILA MAURA MOREIRA DA SILVA:** Угу.

**Thaiana Lima:** opa, essas três últimas não tinha como entrar na sprint passada, né? Então no próximo sprint tem a protocolização por upload, o menal documento que vai reaproveitar a cota que eles estão fazendo agora. A gente já viu o protótipo de tudo isso. E por último, a alteração de caso, né? Porque lá da caja de intimação tem um botão de criar caso e isso é é um pouquinho diferente do que era caso do prontuário. Ele aproveita uma parte da tela, mas ele é um pouquinho diferente. Então o pessoal de design tá finalizando já na quarta que vem eu acho que eu consigo mostrar para vocês o protótipo para entrar no verde que é na dia 22, tá?

**CAMILA MAURA MOREIRA DA SILVA:** Certo.

**Thaiana Lima:** E aí aí dependendo da pontuação, né? porque precisa pontuar pro pessoal. Entraria esse conjunto aqui de três e finalizaria a fase um. Enquanto isso, eh, a gente tá trabalhando na pauta do dia e já tem um um rascunho assim conversar hoje com o outro eh que tá fazendo e a gente pode também mostrar na quarta-feira que vem.

### **01:01:11**

**Thaiana Lima:** Se vocês quiserem ver agora o rascinho que a gente tem, eu posso mostrar, não tem problema.

**CAMILA MAURA MOREIRA DA SILVA:** Pode mostrar

**Thaiana Lima:** Quer ver? Pegar aqui na ponta do pegar direto o líquido fío que é mais fácil. O que a gente começou eh pegar o que tem hoje na pauta do dia, não de forma, deixa eu voltar para ela aqui, mais de estrutura, de organização e tentar colocar até o design system que a gente tem hoje, né? Deux já tá criando o design system. Então, aquele formato de filtros, formato de listas e tem algumas sugestões ali que o Wander fez, que é a pessoa que tá trabalhando com a gente de X. Enquanto o Bernardo tá trabalhando na parte da caixa, eu tenho outra pessoa trabalhando na foto do dia e eu ainda não peguei, não passei muitos refinamentos para ele, mas a gente já tem uma versão para mostrar pelo menos assim dessa, dessa primeira mudança, tá? Então, primeira coisa que a gente faz é fazer aquele filtro do lado direito, né? Porque a foto do dia, assim, deixa eu até fechar esses outros para não acertar minha troca aqui entre a pauta do dia.

### **01:02:41**

**Thaiana Lima:** A pauta do dia tem filtros que ocupam a página inteira, né? A pessoa tem que rolar para ver a primeira linha aqui do encaminhamento. Então, já resolveria essa parte trazendo o filos filtros pra barra lateral, como a gente fez na caixa de intimação, tela e tudo mais. E aí viria a listagem da tanto das de urgência, quanto da dos dos normais, dojamentos normais em seguida, mantendo essa prioridade, né? Porque isso foi colocado aqui de uma forma muito específica, que é para chamar atenção mesmo, porque encam de urgência tem que ficar aqui até ser resolvido. Então, a gente tá mantendo a definição que tinha da época de deixar aqui na frente. Então, essa aqui é a ideia. Eh, deixa eu tirar um pouquinho o zoom inicial da porta do dia. Tá, tá com zoom, né? As margens não sei se não são assim, né? Só para vocês verem melhor. Então aqui a gente colocou todos os filtros aqui na barra lateral com aquelas que a gente colocou aqui, buscar, limpar. Eh, eles estão com os mesmos, tá?

### **01:03:44**

**Thaiana Lima:** mesmo formato, eh, pauta, horário, assunto, procurar um assistido, número de agendamento, tudo aqui. Ele é recolhível, tá? Sem por conta do do link, tá? Mas ele ele recolhe aqui. E do lado aqui a pauta do dia. Eh, tem a primeira sessão aqui de encaminhamento de urgência, tirou aquele vermelho, ficou aqui um amarelinho. Eu vou, é só corrigir que o Vand ele tá aprendendo o verde, né? tá tipo, ó, recebidos hoje, não há recebidos hoje. Eu sei, porque eu ainda não passei os definamentos para ele. Eh, são os encamentos não foram atendidos. São mesmas informações de origem, recebido, assistido. Aqui tem a questão do do alerta, né? assunto, ele pode incluir na pauta e as mesmas ações ficariam aqui. Então, na parte de baixo entra a que já tem na pauta, né, essa lista principal de ajudamentos e coisas que já foram incluídas na pauta. Então, eh, temos as mesmas colunas com algumas diferenças aqui, né? os ícones de prioridade, alerta, eh tenta mais idoso, ficaram aqui perto do nome da mesmos ícones que a gente tem hoje.

### **01:04:54**

**Thaiana Lima:** As informações também da pauta, ele já mantém matéria e assunto, origem fica aqui com status. A diferença é que a origem hoje ela não tinha nome, né? Não sei se o que que vocês acham sobre isso, mas tem que ler aqui para mostrar. Ele não tem nome, você tem que passar o mouse em cima. Aí ele aparece encaminhado pelo verde, encaminhado pela CRC. Então ficou aqui um um nomezinho, né? Que o ícone do Maria tem que eh foi atualizado recentemente, tem que pegar o ícone novo para cá, tá?

**CAMILA MAURA MOREIRA DA SILVA:** M.

**Thaiana Lima:** E a presença aqui tem que é só corrigir um pouco com o Wander que a gente não tem a informação do atendido, né? Procure aqui. Lembrei. Acho que a gente não tem porque o atendido, na verdade tem outra informação. O ícone aqui é de prioridade de atendimento ou presença e falta. Então, presença e falta. Tem as informações aqui. Eh, marcar presença. Marca presente. falta ele daquele aviso lá de optar pra pessoa Ele dá aquele aviso se o caso vai ser encerrado ou não.

### **01:06:04**

**Thaiana Lima:** O aviso hoje ele tá até um pouquinho mais simplificado, né? Ele só pergunta e depois ele ele se tivesse caso, ele ia botar aqui, ó, você quer encerrar o caso, quer deixar o caso aberto? É que a gente colocou um alertazinho aqui, né, que existe caso para ele escolher o que vai fazer. Aí confirmar a falta vai ficar ali presença a falta. Se for desmarcado, desmarcado. Prioridade é o que já tem hoje, que esse negócio aqui é uma prioridade de atendimento lá na hora, né? A recepção que marca, não é aquela prioridade de 80 mais de idoso, não. Eh, e eu uma dúvida que eu já posso trazer para vocês são as ações, né, ali lição aprendida aí da caixa de intimação. Hoje as ações são todas assim explícitas. tem mais ação eh em outros órgãos, ele vai aparecendo aqui embaixo. Se for no SPEN, aparece um outro negócio aqui embaixo, ele vai crescendo de ícones, né? A forma mais fácil que a gente fez aqui eh de também economizar o espaço seria que as ações ficariam no menu, tá?

### **01:07:08**

**Thaiana Lima:** Cadê o link? Tá aqui. Então é prontuário, detalhe do ajamento caminhar assistido, a gente tá retorando todas essas ações possíveis que cada um tem um ícone hoje, menos de gente fazer presença, né? OK. É aqui. Eh, aí não sei o que que vocês acham disso. Já trou um feedback bom. Se a gente pode colocar tudo aqui dentro, a caixa de intimação é diferente. Aqui é mais tranquilo.

**CAMILA MAURA MOREIRA DA SILVA:** Olha,

**Thaiana Lima:** Ou você querem escolher alguns ícones para ficarem sempre visíveis ou todos os ícones têm que ser visíveis. Que que vocês acham pra pauta do dia?

**CAMILA MAURA MOREIRA DA SILVA:** não tô no dia a dia, mas eu eu acho mais clean não ficar exibindo todos os botões e tantos botões e tantas ações em uma única tela. Johnny, talvez discorde ou fale que o pessoal gosta de ver tudo porque são menos flix, mas são muitos ícones para serem exibidos aí dentro. Não sei se vocês vão conseguir ou se vai poluir um pouco a a tela.

### **01:08:10**

**CAMILA MAURA MOREIRA DA SILVA:** Então, particularmente, ou vocês conseguem dar uma proposta de ser minimalista e e exibir, ou por mim seguiria assim mesmo, de clicar nos três pontinhos e e apertar o botar o seguin o que se deseja fazer.

**Diogo Leite Mesquita:** Eu concordo. Acho que pode deixar mais desse desse modo mesmo, Tana. Só uma questão que não sei se hoje quando a pessoa clica no nome da pessoa ali da assistida, ela pode ir direto pro prontuário dele, entendeu?

**Thaiana Lima:** Não pode.

**Diogo Leite Mesquita:** Fazer um link.

**Thaiana Lima:** Pronto. É um outro ícone aqui.

**Diogo Leite Mesquita:** Pois, pois é, porque eu acho que talvez o o mais utilizado é o prontuário. Então, se a gente tira o ícone do prantuo,

**Thaiana Lima:** Ah, entendi.

**Diogo Leite Mesquita:** talvez a gente pudesse colocar ali no direto no nome da pessoa.

**ANDERSON MARINOVIC:** Essa ideia é boa mesmo, hein, Diogo? Pô, o pessoal pede muito.

**Diogo Leite Mesquita:** Ah,

**Thaiana Lima:** Mas aí pode ser a mais,

**Diogo Leite Mesquita:** aí só mais a mais.

**Thaiana Lima:** né? Não precisa ser substituindo o menu.

### **01:09:11**

**Diogo Leite Mesquita:** Isso. Isso teria que tá nos dois lugares, né?

**ANDERSON MARINOVIC:** Perfeito.

**Diogo Leite Mesquita:** tanto ali no ir por pantuário quanto um link no nome.

**Thaiana Lima:** É sim. Nome assistido. Beleza. A gente vai trabalhar melhor nisso aqui na primeira versão aqui. Aqui o underface também tem muitos ícones, eh, muitas cores. Eh, ainação que a gente já faz aqui na parte de cima a gente tem eh o acesso aos encaminhamentos comuns, né, que hoje é o cadê não tá aqui. Que é esse botão azul aqui que o encaminhamento que não é de urgência, ele fica escondidinho aqui num modal também com a opção de incluir na volta do dia. Então aqui virou um slider trabalhar também melhor que eu acho que ficou eh ocupando muito espaço para cada um, né? A gente uma listinha talvez acaba sendo melhor nesse caso, mas seria a mesma formação. Opção de incluir na pauta, OK? Ele volta para cá com a pessoa incluída, né? Que já existe hoje. Deixa voltar para PDF.

### **01:10:17**

**Thaiana Lima:** A gente não alterou e não sei se é a ideia da primeira dessa, desse pacote alterar o PDF, né? para tentar talvez eh um problema que a gente nos PDFs era de ter eh ocupar muito espaço, né? Tem muita informação, o que ocupa muito espaço que faz com que tenha poucos itens por página, porque cada item eh é tem é uma altura grande de tantas informações. Se for prioridade, a gente pode rever. Nesse momento a gente não considerou, tá? O ícul assistido, né? que é o que a gente faz aqui no encaixe, uma coisa, ele já fica explícito aqui na tela, tomando também um um bom espaço formulário de inclusão com a opção de incluir. Ele ficou, na verdade, aqui numa opção incluir assistido, que também vai abrir um slider com pedindo os mesmos dados e ele vai ter um aviso aqui de que vai entrar na pauta no no na no horário, né, que clicou incluir e volto também pra pauta com ele incluído aqui embaixo, tá? Aqui tem uma tem algumas diferenças que a gente tem que trabalhar.

### **01:11:18**

**Thaiana Lima:** Por exemplo, quando eu tô aqui na pauta do dia em um órgão, eu exibo aqui, ó, o nome do órgão e OK. Beleza. Eh, dependendo do órgão que eu entrei com história de pedido tor no spen, que eu também não tô com exemplo de um uma tabela de exemplo boa, né? Não vai ter exemplo aqui em mais. Bora rel. a gente tem eh informações explícitas na tela que variam de acordo com o tipo de agendamento. No de um spen, eu tenho um número de processo regido da pessoa presa. Se eu entro num no outro agendamento que é só CRC, vai ter um número. Deixa eu ver aqui se ele tem algo mais antigo. Só para exibir a tabela já. Aqui tá vela. Alguns itens t número do processo, outros itens vão aparecer pessoa presa e outros itens vão aparecer o número do agendamento e a coisa vai se somando, né, em alguns em algumas situações. Um também dependendo do do item, as opções são diferentes. Aqui de pessoa presa, ele vai ter um outro pantuário aqui, que esse aqui tá sem exemplo.

### **01:12:39**

**Thaiana Lima:** Bom, mas tem o prontuário da pessoa presa que tinha aquelas gradezinhas assim. Então a gente vou ter que trabalhar nessas diferenças porque aqui fica muita informação, né? Se a gente for fazer a mesma coisa replicando aqui, como aqui tem alguns exemplos, o número do processo, agendamento, eu começo também a ter uma poluição aqui pela quantidade de informações explícitas, mas era o pedido da época, era importante o suficiente para que isso não ficasse dentro do ícone de detalhe, ficasse explícito aqui. Então, a gente tá seguindo essa regra. Se vocês acharem que não, que algum dessas dessas questões que são explícitas e que podem ser removidas e colocadas no detalhe, que esse modalzinho que detalhe, aí é hora da gente conseguir fazer essa melhoria.

**CAMILA MAURA MOREIRA DA SILVA:** Mirando, eu colo eu colocaria no detalhe, mas que né, sei como é o dia a dia, se as pessoas de fato olham isso.

**Thaiana Lima:** É,

**CAMILA MAURA MOREIRA DA SILVA:** Colocaria no detalhe,

**Thaiana Lima:** eu também não todas as

**CAMILA MAURA MOREIRA DA SILVA:** então eu colocaria no detalhe.

**Thaiana Lima:** versões, tanto processo, quanto ajudamento, quanto a pessoa presa, qualquer complemento que aparecesse aqui.

### **01:14:03**

**CAMILA MAURA MOREIRA DA SILVA:** que ela é porque eu te pergunto o que que ela vai fazer com essa informação exibida aí na hora, entendeu? Eh, tá ali o agendamento da CRC do Antônio Ferreira Lima. Ele vai ver essa informação e isso vai gerar qual qual ação nele? Saber desse agendamento da CRC ou saber o número do processo na tela.

**Thaiana Lima:** É,

**CAMILA MAURA MOREIRA DA SILVA:** Então,

**Thaiana Lima:** não sei como eles estão usando isso hoje.

**CAMILA MAURA MOREIRA DA SILVA:** eh, aí tem que tem que resgatar o porque que isso foi exibido, mas de qualquer forma, alguém ia falar

**ANDERSON MARINOVIC:** Só uma coisa, CRC, CRC marca faz agendamento para vara também.

**Thaiana Lima:** ajamento não, porque a vara não tá abrindo pauta e para RC, mas faz encaminhamento.

**ANDERSON MARINOVIC:** O número do processo, por exemplo, poderia ser útil, mas ficar exposto ali, mas se não ficar exposto, ficaria onde? Podia, por exemplo,

**Thaiana Lima:** ficaria aqui, ó.

**ANDERSON MARINOVIC:** se eu tivesse na vara aí,

**Thaiana Lima:** Eu já tenho um botãozinho de detalhes.

### **01:15:08**

**ANDERSON MARINOVIC:** aí ele consegue entrar no caso.

**Thaiana Lima:** Ele consegue entrar no caso por esse botão de prontuário. Ele poderia acessar as informações extras aqui sem ter que ir, no caso, só por esse modal aqui.

**ANDERSON MARINOVIC:** Vamos lá. Se tivesse algum que fosse dentro do modal, algum botão que abrisse o caso,

**Thaiana Lima:** P.

**ANDERSON MARINOVIC:** eh, por exemplo, vamos lá. Eu tô, a gente, se eu tô pensando na vara já,

**CAMILA MAURA MOREIRA DA SILVA:** Ja.

**ANDERSON MARINOVIC:** tá? Eu acho que a tendência é a gente colocar vara no futuro, tá? Para você agendar também para vara. Eu acho que essa é a tendência, mas vamos ver. Vamos supor, vara. O cara tá agendado hoje. Tenho 10 pessoas para agendar agendados. Eu quero ver o processo, quero ver o caso dessas 10 pessoas. Vou adiantar o atendimento olhando o caso antes dela chegar. Então seria legal assim pro prontuário. OK. Eu vou ter que clicar lá na pessoa e pro prontuário depois clicar no caso

### **01:15:57**

**Thaiana Lima:** Não, não.

**ANDERSON MARINOVIC:** prontuário.

**Thaiana Lima:** Se tiver um caso social, Dr. Anderson, aqui eu listo encaminhamentos e agendamentos, né? Mas o encaminhamento e ajendamento pode ter um caso vinculado já. Se tiver, ele deve abrir o prontuário com o caso aberto.

**ANDERSON MARINOVIC:** Ah, ótimo. Então é isso aí. Isso é porque eu já consigo clicar no nome da pessoa lá que nem a gente falou antes, ou clicar no ícone do prontuário, já ir pro prontuário com o caso aberto e e já consigo olhar ali o caso que tá marcado.

**Thaiana Lima:** Consegue essas informações rápidas que aparecem hoje. Deixa eu entrar em produção. Elas são simplesmente de visualização. Nenhuma dessas informações que eu falei tem link ou tem qualquer outra verificação. É só realmente que foi pedido essa informação importante para eu diferenciar esse agendamento aqui. É saber qual o processo, é saber qual a pessoa presa que a familiar veio falar sem ter que entrar no caso para descobrir. Então, sem ter que entrar no caso para descobrir, a gente consegue fazer naquele detalhe aqui, ó.

### **01:17:05**

**Thaiana Lima:** Aqui, pronto, tem vários exemplos de processo aqui, tá vendo? Eu poderia eh não ter isso aqui e ter isso aqui dentro. E a informação do caso seria aqui no próprio ícone do prontuário. Vê se vai abrir. Abriu, ó. abrir o caso certinho, o caso daquele processo no prontuário da pessoa, isso ali já faz.

**ANDERSON MARINOVIC:** A nossa dúvida é só o número do processo ali.

**Thaiana Lima:** É porque isso nesse exemplo é o número do processo, mas pode ser eh outro outra informação. A gente tem uma variação aqui de informações de complementos ou DP surpresa que tem agendamento.

**ANDERSON MARINOVIC:** Se tem outras informações.

**Thaiana Lima:** Quer pegar um dan?

**ANDERSON MARINOVIC:** É, se tem outras informações, nem caberia tudo ali, né? Aí é muito poluído.

**Thaiana Lima:** Alguém sabe do Dr. Anderson que usa muito verde?

**ANDERSON MARINOVIC:** Que que vocês acham? Camila acha que tem que deixar no detalhe, tá? Eu concordo com a Camila,

**Thaiana Lima:** Ah.

**ANDERSON MARINOVIC:** acho.

**Diogo Leite Mesquita:** Tem tem só um detalhe,

**ANDERSON MARINOVIC:** É.

**Diogo Leite Mesquita:** Dr. Anderson, que as varas usam a pauta interna, né, para remarcar a volta no retorno quando ligam entrega de documentos.

### **01:18:29**

**Diogo Leite Mesquita:** Eu sei que tem varas que usam a pauta interna e eu não sei se para eles é relevante ter o número do processo ali, né?

**ANDERSON MARINOVIC:** Acho important, acho legal ter, tá? Se para mim, se tivesse ainda clicável aí o número do processo, você ainda clica, abre o processo. Quanto mais clicável ali em cima para agilizar que nem a ideia do prontuário, quanto mais eh aí o cara, por exemplo, o número de processo para vári muito importante, tá? Para mim era o que a primeira coisa que eu ia olhar no atendimento assim, eu eu olhava o caso para saber se algum estagiário tinha colocado alguma informação ali de atendimento aos familiares, mas o mais importante era abrir o processo, tá? Quando eu ia atender o cara, uma pessoa na minha parte criminal, o que eu olhava primeiro era o processo. Aí depois eu olhava o andamento do caso do verde para saber se tinha alguma coisa lá, tá? Mas eu olhava primeiro o processo, tá? Se tiver o Eu acho que sim,

**Thaiana Lima:** de fato importante suficiente para ficar aqui bem na cara perto dessa

### **01:19:27**

**ANDERSON MARINOVIC:** tá?

**Thaiana Lima:** tira

**ANDERSON MARINOVIC:** E ainda clicável, clicável que você vai e abre a árvore do processo, aquele como se fosse naquela busca, sabe? Aquela busca de que a gente põe o número do processo e abre

**Thaiana Lima:** que vai paraa busca ou vai pro pra árvore ou vai para onde?

**ANDERSON MARINOVIC:** o que o que que acontece quando a gente põe o lá na tela, na tela inicial, acho que tem aquela lupa esse daí.

**Thaiana Lima:** Aqui em cima.

**ANDERSON MARINOVIC:** Isso. Eu faria o mesmo comportamento daí, tá?

**Thaiana Lima:** Ele vai para consultar processo para

**ANDERSON MARINOVIC:** É isso aí. Eu faria, eu seguiria isso,

**Thaiana Lima:** cá.

**ANDERSON MARINOVIC:** eu mostraria isso daí já o o número do processo clicável para abrir essa tela e o a pessoa o nome da pessoa também clicável para

**Thaiana Lima:** Tá.

**ANDERSON MARINOVIC:** abrir o prontuário.

**Thaiana Lima:** Uhum.

**Diogo Leite Mesquita:** B

**ANDERSON MARINOVIC:** Tem excluir o outro ícone lá.

**Thaiana Lima:** E os os outros complementares, número de ajendamento,

**ANDERSON MARINOVIC:** E aí não,

**Thaiana Lima:** se aparecer o nome da pessoa presa,

**ANDERSON MARINOVIC:** aí aí eu acho que tem que deixar lá.

### **01:20:23**

**Thaiana Lima:** isso aqui pode ficar dentro.

**ANDERSON MARINOVIC:** Acho que sim, tá? Porque senão não vai caber, né? Vai ficar muita coisa. Agora a pessoa presa não tem um iconezinho que vai

**Thaiana Lima:** vai pro prontuário dela, mas tem algumas situações que a gente exibe aqui outros nomes.

**Diogo Leite Mesquita:** Угу.

**Thaiana Lima:** Ali onde eu tava, ele tava exibindo o número do agendamento da CRC. Aqui ele exibe o número do processo. Então, dependendo do tipo, a gente pode colocar uma formação complementar diferente. Gente,

**ANDERSON MARINOVIC:** processo é importante para caramba. Agora eu que aparece só o iconezinho se é preso, se é tem um na outra tela tinha um ícone de idoso, prioridade, eu acho.

**Thaiana Lima:** É, ele fica fica com um ícone que aqui tá no protótipo.

**ANDERSON MARINOVIC:** Aí, aí, aí, exatamente, ó, esse ícone é legal.

**Thaiana Lima:** Isso já existe. Isso já existe também.

**ANDERSON MARINOVIC:** Então isso aí já adianta preso.

**Thaiana Lima:** Beleza.

**ANDERSON MARINOVIC:** A gente chegou combinar o ícon é a não é algema, né? Que não se pega bem.

### **01:21:30**

**ANDERSON MARINOVIC:** Eu não me lembro qual que era o ícone do preso.

**Thaiana Lima:** É, eu não lembro.

**ANDERSON MARINOVIC:** Ah, mas não importa. Mas é isso aí, ó. Qualquer o número do processo, o íconezinho ali de uma prioridade, mas mais coisa escrita deixaria no detalhe.

**Thaiana Lima:** Tá. E outras coisas que a gente vai que a gente Vai.

**ANDERSON MARINOVIC:** Que que vocês decidir isso sozinho, eu quero que vocês falem aí o que que vocês achem, tá?

**CAMILA MAURA MOREIRA DA SILVA:** Eu gosto da ideia do processo ser clicável.

**ANDERSON MARINOVIC:** Se eu acho que eh,

**CAMILA MAURA MOREIRA DA SILVA:** Que que só exibir informação por exibir informação? Eh, é muita coisa, mas se ele é por isso que eu per qual é a ação, se se tem uma ação por trás desse desse da exibição da informação, aí eu acho que pode contribuir,

**ANDERSON MARINOVIC:** facil facilita.

**CAMILA MAURA MOREIRA DA SILVA:** pode melhorar.

**ANDERSON MARINOVIC:** facilita porque o cara já clica ali em cima, já abre aquela tela do consultor processo.

**CAMILA MAURA MOREIRA DA SILVA:** Então aí, Taiana, exibe exibe o número do processo clicável.

### **01:22:22**

**Thaiana Lima:** melhoria. Uhum.

**Diogo Leite Mesquita:** É,

**Thaiana Lima:** incluindo melhorias aí da da pauta atual,

**Diogo Leite Mesquita:** mas eh mais uma vez,

**CAMILA MAURA MOREIRA DA SILVA:** É.

**Thaiana Lima:** né?

**Diogo Leite Mesquita:** como a gente vai mudar uma página importante, se a gente tiver novas funcionalidades, né, a gente talvez convença mais fácil a mudança para as pessoas, né? Não, a gente tá mudando o que a gente tá melhorando, vai ser responsivo,

**Thaiana Lima:** Uhum.

**Diogo Leite Mesquita:** vai ter funcionalidades a mais. Então, a gente vai levar porrada de qualquer jeito.

**Thaiana Lima:** É uma evolução, né?

**Diogo Leite Mesquita:** É, então assim, se a gente deixar coisas melhores e concordo que vai ser mais fácil o pessoal

**Thaiana Lima:** Sim.

**Diogo Leite Mesquita:** aceitar.

**Thaiana Lima:** a gente tem algumas funcionalidades eh desenvolvidas que não tão em produção ainda, como autoradas mais recentes na todo dia.

**CAMILA MAURA MOREIRA DA SILVA:** M.

**Thaiana Lima:** Então não sei o tempo disso, mas se for o caso de subir junto também já é uma é um argumento desse. Por exemplo, a gente tinha a o ícone para avisar que esse agendamento que tem agendamentos futuros dessa pessoa aqui no órgão, né?

### **01:23:23**

**Thaiana Lima:** Daquele problema que as pessoas se agendavam várias vezes, né? Então, tem alguns eh algumas outras coisas que a gente pode também dar essa essa ideia se não for subir antes. Aí eu não sei como tava o programa de deploy para subir com o pessoal, porque tudo que a gente vai ter que fazer aqui já vai se contando com o que já foi desenvolvido, não necessariamente que está em produção, né? Então essas coisas que vocês que o usuário ainda não viu, mas vai ver quando chega aqui também. Eh, Nem vamos trabalhar mais nessa nessa tabela, porque se você eh anotar aqui, quando eu troco a data, essa tabelinha aqui também muda um pouquinho, né? Se eu pegar datas futuras ou passadas, tem algumas informações aqui que eu não consigo eh mexer. Por exemplo, aqui, tá vendo? assumiu a parte de prioridade, assumiu a parte de presença. Então, existe uma variação dessa tabela, nas colunas dessa tabela, de acordo com a data que eu busco. Então, a ideia é manter isso aqui, que é o comportamento ser mantido.

### **01:24:36**

**Thaiana Lima:** Eh, e aí de de questões a mais que o Anderson já sugeriu aqui seria uma visualização rápida aqui de algumas situações. Então queria até ver com vocês, né, o quanto isso aqui é importante, o quanto faz sentido, tá aqui. Eh, ele tinha colocado aqui alguns contadores, então, dessa tabela que eu tô vendo aqui toda, né, tem dois marcados com presença, tem uma pessoa marcada com falta, tem uma pessoa, um que tá desmarcado, que não necessariamente tá na tela porque tem um filtro de ativo, né, desmarcado, não aparece por padrão. tem um prioritário, prioridade que a gente ainda não subiu também, né, aquela prioridade de que veio da SAR RC, mas virou uma prioridade do assistido de atendimento. Eh, e o aguardando é meio que todo mundo, né, o restante que não teve a presença aqui. Isso não existe. Voltar aqui. Deixa eu fechar. Isso não existe na pauta. Deixa eu voltar para pra data de hoje, que é o completo. Eu não consigo saber aqui quantas pessoas, eu tenho que dar uma olhada em quem quem já foi dado presença, que foi dado falta.

### **01:25:41**

**Thaiana Lima:** Não é um filtro e não é um contador. Então a pergunta, isso aqui eh é útil ou legal pro usuário como contador, como filtro ou não precisa? Ele vai olhar a listagem mesmo?

**CAMILA MAURA MOREIRA DA SILVA:** Eu acho legal. diria.

**Diogo Leite Mesquita:** filtro, principalmente, Taiana, mas ainda não não sei se as pessoas vão entender bem que é o filtro isso aí, né?

**Thaiana Lima:** É, ele clicaria aqui.

**Diogo Leite Mesquita:** É um modo de filtrar, certo?

**Thaiana Lima:** Isso conseguiria combinar com esses

**Diogo Leite Mesquita:** Só que aí você consegue combinar o filtro.

**Thaiana Lima:** filtros laterais.

**Diogo Leite Mesquita:** Ah, tá, tá. Então, beleza, tranquilo. Eu eu acho que você não falou, mas eh a ordenação, hoje a gente tem alguma tipo de ordenação aí, eu não não vê ordenação

**Thaiana Lima:** Hoje a ordenação é é padrão, se eu não me engano, é pela data aqui,

**Diogo Leite Mesquita:** pela data,

**Thaiana Lima:** né?

**Diogo Leite Mesquita:** né? Data e horário, né?

**Thaiana Lima:** Data e horário. É, já pediram que essa ordenação fosse por algum outro critério?

### **01:26:57**

**Diogo Leite Mesquita:** Não, não pediram. Yeah. Teve um pedido lá em sugestões, mas aí também acho que foge do do do caso aqui era a pessoa quando tá no prontuário incluí ela a pessoa direto no na pauta, né? Às vezes ela tá vendo a pessoa ali, né? ainda tá vendo o prontuário dela, tá para atender e quer jogar ela direto na pauta, mas aí acho que

**Thaiana Lima:** como se preenchesse isso aqui. Isso aqui,

**Diogo Leite Mesquita:** é isso já é para incluir na pauta, né? Tô entendendo.

**Thaiana Lima:** isso aqui é é esse incluind na pauta aqui, ó. Isso aqui inclui direto na pauta no horário atual. Ele clicou aqui,

**Diogo Leite Mesquita:** Uhum.

**Thaiana Lima:** ele vai pegar o horário dessa pauta e incluir. Poderia então do prontuário chamar essa mesma funcionalidade, já preenchendo a pessoa, talvez.

**Diogo Leite Mesquita:** Entendi.

**Thaiana Lima:** Mas aí é outra coisa,

**Diogo Leite Mesquita:** Aí,

**Thaiana Lima:** né?

**Diogo Leite Mesquita:** eh, outra coisa aí, só de dúvida ainda, coisas de pessoas falaram, você falou que tenho presença e atendido, né?

### **01:28:01**

**Diogo Leite Mesquita:** Eu não lembro qual que era a diferença.

**Thaiana Lima:** Não, eu eu aqui o Anderson confundiu aqui. O atendido também não achei não. Acho que era uma ideia, existia essa ideia de de marcar quem foi atendido, porque a pessoa ela pode marcar com presença lá na recepção, depois ela desiste, vai embora. E e teria uma diferença, mas eu acho que não foi desenvolvido o jogo.

**Diogo Leite Mesquita:** Ué, mas eu acho que a gente não precisa chegar nesse detalhe, não. Ficar meio meio complexo. Tô entendendo que presente atendido tem a mesma função. Eh, o que tinha era que às vezes as pessoas não clica, né, no presente, né, no da pessoa, mas eh efetivamente acaba fazendo algum tipo de associação da pessoa, algum tipo de atividade. Então, é difícil de falar, né, que ah, às vezes a pessoa bota um andamento, né, não atendia essa pessoa porque ela não veio.

**Thaiana Lima:** É, tá, não veio.

**Diogo Leite Mesquita:** E aí? E aí automaticamente falar que como teve andamento naquele caso daquela pessoa, falar que ela tá presente é ruim, mas é algumas pessoas não marcam, né?

### **01:29:13**

**Diogo Leite Mesquita:** O o atendido aí tem um problema, mas enfim, de modo geral, a tela lá atende. Eu fico mais uma vez, eu só fico preocupado porque as pessoas estão acostumadas e quando vê uma coisa nova, às vezes tem aquele receio de reclamar, né? Poxa, eu achava isso fácil e agora hum ficou mais difícil. Por que que vocês mexeram? Quem que pediu para mexer nisso?

**Thaiana Lima:** É,

**Diogo Leite Mesquita:** Então eu acho que a gente tem sempre que dar facilidades e melhorias, né? Então essa questão da que você falou de dar outra melhoria junto,

**Thaiana Lima:** eu sim,

**Diogo Leite Mesquita:** acho que é importante.

**Thaiana Lima:** tem alguma coisa que a gente tenha que manter mais parecido com o que tem. Por exemplo, aqui a presença e a falta, eles estão bem diferentes aqui. Não sei se vale voltar com ícone, ter alguma identidade que seja mais parecida com o que o usuário vê hoje.

**Diogo Leite Mesquita:** Não sei.

**Thaiana Lima:** É. Eu acho que aqui em cima só aqui ele botou uma funçãozinha, um atalho, né,

### **01:30:23**

**Diogo Leite Mesquita:** Eu

**Thaiana Lima:** para trocar de data paraa frente, para trás, a data de hoje, poder sempre voltar pra data de hoje aqui com um atalho, caso ele tenha voltado muito. Então, algumas facilidades que que eles pensam, né, como experiência de usuário,

**Diogo Leite Mesquita:** tô pegando aqui uns detalhes que eu tinha que a pessoa recebeu uma mensagem automática do atendimento presencial eh toda vez que o agendamento de uma demanda no na pauta interna. Você lembra se essa regra continua ou isso foi mudado?

**Thaiana Lima:** não, a gente fez uma ISO pro usuário.

**Diogo Leite Mesquita:** Quando recebeu não

**Thaiana Lima:** Você tá falando do agendamento interno,

**Diogo Leite Mesquita:** isso, pauta interna

**Thaiana Lima:** não para mais de mensagem. Agora eu não entendi a relação da mensagem com pauta interna.

**Diogo Leite Mesquita:** quando agendava para pauta interna, o pessoal tava reclamando que tava recebendo uma mensagem automática.

**Thaiana Lima:** Ah, sim. Não, isso a gente fez uma iso pro usuário que tá agendando ele clicar se ele quer ou não notificar o assistido.

**Diogo Leite Mesquita:** Tá, ele subiu já não lembro.

### **01:31:22**

**Thaiana Lima:** Não sei dizer.

**Diogo Leite Mesquita:** Tá, tinha uma reclamação disso.

**Thaiana Lima:** Eu

**Diogo Leite Mesquita:** Aproveitar que tá mexendo na tela só para

**Thaiana Lima:** não sei se isso tá a partir daqui, porque aqui eu acho que ele não cria agendamento,

**Diogo Leite Mesquita:** tudo bem. Depois a gente

**Thaiana Lima:** ele cria só um item na pauta. Posso até botar aqui para verificar que a outra a parte da agenda e do caso você aqui já foi.

**Diogo Leite Mesquita:** e dá para excluir um agendamento aí. em pauta interna que foi feita por engano.

**Thaiana Lima:** Pauta interna eu acho que sempre dá. Que não tinha era excluído da CRC do dos outros meios. Aqui não vou ter exemplo de pauta interno, pessoal.

**Diogo Leite Mesquita:** Porque aí ali na ação provavelmente teria mais um iconezinho de excluir.

**Thaiana Lima:** excluir. Sim.

**Diogo Leite Mesquita:** Quando for interna,

**Thaiana Lima:** Rel.

**Diogo Leite Mesquita:** teria uma, naquela listagem que você botou, teria uma nova função que é excluir, né?

**Thaiana Lima:** É, agora existe também o conjunto de funcionalidades.

### **01:32:30**

**Thaiana Lima:** Isso me lembrou, tá falando porque isso me lembrou que estão no backlog, que alteram falta todo dia e a gente não sabe se elas devem ser comparadas aqui, se elas ainda fazem sentido, porque elas são antigas. Isso era uma delas que tinham um pedido pros órgãos poderem cancelar um ajamento que chegou aqui na pauta dele porque a CRC fez, porque o aplicativo fez. Eh, então não sei se ainda é um pedido, mas tem a ver com que você falou e tem alguns outros pedidos nessa nessa linha. Incluiu um aqui. Aqui foi, ó, tem aqui de excluída a pauta que é a pauta

**Diogo Leite Mesquita:** É para mim não,

**Thaiana Lima:** interna.

**Diogo Leite Mesquita:** não aparece aí não. Mas beleza.

**Thaiana Lima:** É esse vermelho. É esse vermelhinho aqui.

**Diogo Leite Mesquita:** É só quando é interna, né?

**Thaiana Lima:** É quando é interna.

**Diogo Leite Mesquita:** Eu

**Thaiana Lima:** É uma coisa que eu separei para em algum momento falar com vocês, que a gente fez uma listinha aqui, Heraldo, tá? Tô apagando eh riscando aqui que não faz sentido, mas alguns não foram nem desenvolvidos, outros ficaram meio para trás alguns pedidos, tipo, né, de ordenação, mexer no assunto, eh, algumas questões de eu poder apagar.

### **01:33:50**

**Diogo Leite Mesquita:** tô vendo também uma listagem antiga aqui de sugestões só de coisas de pauta. Tô tentando aproveitar para discutir mais coisas de layout,

**Thaiana Lima:** É só coisa de Ja.

**Diogo Leite Mesquita:** não de melhoria, né? Porque realmente tem muita melhoria. É isso da minha foi aqui.

**Thaiana Lima:** Essa é a primeira versão que que ele entregou para mim. Eh, já tinha anotado alguns refinamentos, tem essas questões que vocês falaram, já foi bom até pegar esse feedback, mas visualmente assim, vocês têm alguma outra orientação pra gente continuar refinando isso aqui?

**Diogo Leite Mesquita:** É, eu não, questão que eu eu não uso pauta do dia do meu dia a dia, mas que é uma grande dificuldade assim.

**Thaiana Lima:** Beleza.

**CAMILA MAURA MOREIRA DA SILVA:** compartilho da mesma sensação assim, olhando do ponto de vista de, né, de um sistema sendo apresentado, uma tela sendo apresentada, tá intuitiva, tá interessante. Agora o real impacto ali na ponta.

**Diogo Leite Mesquita:** E e aí já tá já tá responsivo,

**ANDERSON MARINOVIC:** Olha

**Diogo Leite Mesquita:** né, Tana, né?

### **01:35:13**

**Thaiana Lima:** Sim,

**Diogo Leite Mesquita:** Você consegue diminuir a tela aí, só pra gente ver como é que fica?

**Thaiana Lima:** eu não sei se o protótipo

**ANDERSON MARINOVIC:** só, eu também não usava a tela alta do dia, tá? Mas assim, pensando em, pô,

**Thaiana Lima:** Não,

**ANDERSON MARINOVIC:** posso utilizar,

**Thaiana Lima:** não tem

**ANDERSON MARINOVIC:** tem que ter essas facilidades, esses atalhos de clicar, abrir já direto as coisas. Mas sim, olhando a tela ali, eu até usaria para quando eu voltar pro meu órgão deação, pretendo usar essa tela. Mas eu também não usava, tá? Também nunca usei essa tela.

**Thaiana Lima:** consegui mexer na parte da responsabilidade aqui. aqui. Mas talvez seja porque é o primeiro rascunho que ele fez também.

**Diogo Leite Mesquita:** Você abrse numa janela e diminuir a janela no vai não. teoria.

**Thaiana Lima:** Não, eu puxei aqui porque tirou da da apresentação, mas eu puxei e diminuí,

**Diogo Leite Mesquita:** Ah, sim. Tá. E não foi,

**Thaiana Lima:** né?

**Diogo Leite Mesquita:** né?

**Thaiana Lima:** Ainda não foi.

### **01:36:06**

**Diogo Leite Mesquita:** Mas tá,

**Thaiana Lima:** Ele deve ter mais vai ser porque ele não aplicou ainda nesse protótipo.

**Diogo Leite Mesquita:** mas tá tá tudo bem.

**Thaiana Lima:** E tem a versão mobile também que ele ainda não entregou. Mas isso é pra gente assim, em questão de desenvolvimento, isso só começaria depois que a parte da caixa tivesse entregue que de entregue de desenvolvimento, né, que seria para janeiro. Então, a gente tem esses dias aí para para trabalhar. Acho que é isso. Conforme tiver mais uma evolução aqui, eu mostro para vocês.

**Diogo Leite Mesquita:** para fazer

**ANDERSON MARINOVIC:** Então, acho que é isso. Então,

**CAMILA MAURA MOREIRA DA SILVA:** Beleza.

**ANDERSON MARINOVIC:** mais alguma coisa?

**CAMILA MAURA MOREIRA DA SILVA:** Até, né? Acho que daqui eu acho que não tem mais nada.

**Thaiana Lima:** Então, do meu lado também não.

**JHONY DE PAULA BOTELHO:** Thaiana, o Yann tinha me pedido para verificar. Acho que ele falou com você sobre tipo de anexo na protocolização.

**Thaiana Lima:** É, ele falou para para levantar, mas ele não tava aqui.

### **01:37:22**

**Thaiana Lima:** Acabei nem falando. Eu tô tentando entender, na verdade, o que aconteceu, né? Porque a gente tem uma teve uma iso que altera o essa iso especificamente que ele falou era do eprocos

**JHONY DE PAULA BOTELHO:** Mum.

**Thaiana Lima:** tipos de documento e os tipos de petição, tipo de anexo serem selecionáveis. Parece que houve alguma questão de colunas lá do que o XzemL olha para preencher isso. Eu tô eu tenho que conversar, eu tô conversando com o Felipe, que é o desenvolvedor, e com o Rafael, que é de banco, para eu entender, porque essa parte de o requisito tá tá certo, né? Eh, pelo que eu entendi, talvez eu só tenha que o XML do EPROC especificamente olhar para um outro código, não porque ele tá olhando agora, que é o código que o Rafael fez lá na carga,

**JHONY DE PAULA BOTELHO:** É basicamente isso.

**Thaiana Lima:** né? Ela

**JHONY DE PAULA BOTELHO:** Eu acho que simplesmente se a gente colocasse na protocolização a possibilidade de escolher o tipo de petição, resolveria, igual já é no que essa mexe nos anexos, né?

### **01:38:20**

**Thaiana Lima:** mexe nos anexos, mas naquele tipo de petição que fica lá em cima também, né, para tudo certificado.

**JHONY DE PAULA BOTELHO:** Isso. Então eu acho que só de a petição poder ser selecionável o tipo de da petição já resolveria.

**Thaiana Lima:** Então,

**JHONY DE PAULA BOTELHO:** Mas é

**Thaiana Lima:** mas a mas a lista que tá lá tá certa? Então, a coluna tá certa.

**JHONY DE PAULA BOTELHO:** porque a iso alterou o tipo de petição para ele usar o mesmo tipo que a gente seleciona lá em cima,

**Thaiana Lima:** Sim.

**JHONY DE PAULA BOTELHO:** mas hoje isso tá dando erro. Seguindo.

**Thaiana Lima:** Tá. Ah, então então é outra coisa, né? É liberar A a seleção do arquivo, o arquivo petição tá falando

**JHONY DE PAULA BOTELHO:** Isso. O arquivo petição, o tipo de petição está OK, mas o arquivo do o código do arquivo da petição foi deu esse

**Thaiana Lima:** Ah, tá,

**JHONY DE PAULA BOTELHO:** problema.

**Thaiana Lima:** entendi.

**JHONY DE PAULA BOTELHO:** Foi bem difícil perceber isso.

**Thaiana Lima:** Ah, assim, é porque esse negócio é confuso.

### **01:39:19**

**Thaiana Lima:** Esses códigos de dominí, tipo petição, tipo documento, tipo documento local, é confuso.

**JHONY DE PAULA BOTELHO:** É.

**Thaiana Lima:** Beleza, então vou vou levar essa questão. pro pessoal que aí se eu resolvendo aí eu tenho que criar outra iso porque de fato o pedido inicial era liberar anexos, né, que é o que tava escrito lá.

**JHONY DE PAULA BOTELHO:** Sim,

**Thaiana Lima:** Mas aí resolvendo essa questão criou a o eixo de liberar o tipo de do arquivo para edição.

**JHONY DE PAULA BOTELHO:** perfeito. Так.

**Thaiana Lima:** Beleza?

**Diogo Leite Mesquita:** Tenho um uma última aqui, desculpa só que eu tô tentando rever coisas antigas de temas que a gente tá falando e aí aí deixa paraa aprovação do Dr. Anderson que foi um pedido de irmã defensora N que quando colocasse presença ou falta numa pessoa na pauta, eh, essa informação ficasse no no andamento do caso. Tô entendendo principalmente a falta, né? que aí a pessoa falta e aí quando a pessoa chega lá, né, do nada vai buscar pelo prontório da pessoa, ter aquela informaçãozinha que ela faltou aquele dia.

### **01:40:29**

**Thaiana Lima:** Isso é tranquilo. Mas eu não lembro de ter chegado pra gente.

**Diogo Leite Mesquita:** Eh, tá naquela planilha antiga, eu tô tentando filtrar ela aqui.

**Thaiana Lima:** Ah, porque a gente nem chegou,

**Diogo Leite Mesquita:** E aí eu vi aqui todo eh tudo que eu falei para vocês de pauta tá naquela planilha.

**Thaiana Lima:** né, lá. Aham. Dos 400 itens.

**Diogo Leite Mesquita:** consegui falar isso.

**Thaiana Lima:** É.

**Diogo Leite Mesquita:** Eu tô em 158 aqui e aí eu consegui falar com você todos esses de pauta e esse é um relevante que

**Thaiana Lima:** Tá,

**Diogo Leite Mesquita:** eu que eu li aqui.

**Thaiana Lima:** vale fazer isso então agora

**Diogo Leite Mesquita:** É, pelo menos deixar escrito. Pode ser, Dr. Anderson. Eh, se a pessoa levar uma falta, isso deixar no andamento do caso uma eh imagina que isso não é

**ANDERSON MARINOVIC:** Claro,

**Thaiana Lima:** automático.

**ANDERSON MARINOVIC:** pode ser. Perfeito.

**Thaiana Lima:** A a presença também ou só falta?

**Diogo Leite Mesquita:** tão Pode deixar a presença também até

**ANDERSON MARINOVIC:** Ah, eu não sei.

**Diogo Leite Mesquita:** um registrozinho. É só um andamento, né?

**Thaiana Lima:** Uhum.

**Diogo Leite Mesquita:** Acho que não é nada tão complexo de ser feito, né?

**Thaiana Lima:** Tá.

**Diogo Leite Mesquita:** informmação a mais no andamento é isso. Obrigado,

**Thaiana Lima:** E é isso. Então, eu tinha para que a quarta que vem sexta-feira,

**Diogo Leite Mesquita:** É isso.

**Thaiana Lima:** tá?

**Diogo Leite Mesquita:** É isso.

**Thaiana Lima:** Tem sprint mais tarde também.

**Diogo Leite Mesquita:** Temos,

**ANDERSON MARINOVIC:** Então,

**Diogo Leite Mesquita:** temos. Tá bom.

**ANDERSON MARINOVIC:** boa tarde então,

**Diogo Leite Mesquita:** Parabéns aí.

**CAMILA MAURA MOREIRA DA SILVA:** Mais fácil,

**Diogo Leite Mesquita:** Obrigado aí,

**Thaiana Lima:** Obrigada,

**Diogo Leite Mesquita:** pessoal.

**Thaiana Lima:** gente. Т.

**ANDERSON MARINOVIC:** tchau. Yeah.

**Thaiana Lima:** Чаму?

**CAMILA MAURA MOREIRA DA SILVA:** pessoal.

**Eduarda Alves:** Tchau. Boa tarde.

**Rodrigo Feitosa Gonçalves:** M.

### **A transcrição foi encerrada após 01:41:58**
