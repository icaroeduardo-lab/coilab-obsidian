---
tipo: reuniao
data: 2026-12-02
hora: "10:16"
convidados:
  - Diogo Leite Mesquita
  - Anderson Marinovic
  - Yann Naylor Francisco
  - Thaiana Lima
  - Gustavo Pinto
  - Camila Maura Moreira da Silva
  - Icaro Luiz Albar Eduardo
falaram:
  - Felipe Martins Costa Brito
  - Anderson Marinovic
  - Diogo Leite Mesquita
  - Thaiana Lima
  - Yann Naylor Francisco
projeto: Verde
fonte: "Anotações do Gemini (e-mail de 02/12, 12h07)"
gravacao: 
tags:
  - reuniao
  - verde
---

# Alinhamento Requisitos Verde

> Ata gerada automaticamente pelo Gemini; pode conter erros. Não há transcrição anexa.

## Resumo

Alertas e tags no Verde (vínculo ao caso, ao prontuário e ao órgão, e quem pode remover), consulta de órgãos de atendimento por número de processo (site com as APIs de processos e de órgãos), caixa de intimação (volta a abrir direto a cota salva), módulo de tutela para os núcleos especializados da capital, intimações sem caso (inquérito e equívocos do DCP), vinculação de intimações de um processo a um órgão, reversão temporária do bloqueio de edição da cota e recuperação de senha por e-mail pessoal.

## Decisões

### Precisa de mais conversa

- **Bloqueio digital condicionado à corregedoria.** O bloqueio automático de agendamentos pelos canais digitais depende de manifestação formal da corregedoria.
- **Vínculo de intimações a um órgão.** A proposta de vincular as intimações de um processo a um órgão específico segue para análise de viabilidade técnica.
- **Nome da tag de gratuidade.** O Anderson avalia trocar "negativa de gratuidade" por "ausência de hipossuficiência", após confirmar com a equipe.

### Alinhada

- **Vínculo das tags de alerta.** Negativa de gratuidade vai no prontuário geral do assistido; impedimentos e suspeições, no órgão ou defensor; inviabilidade jurídica, obrigatoriamente no caso específico.
- **Exibição e remoção.** Os alertas aparecem na pauta do dia do órgão e na visualização dedicada da CRC; só administradores do órgão e operadores da CRC removem a tag de gratuidade.
- **Cota salva.** A caixa de intimação volta a redirecionar direto à cota salva, sem o aviso intermediário.
- **Módulo de tutela.** Habilitado para os núcleos especializados da capital (como Nudem e Decom) com competência para propor ACP, por tipo de núcleo e região; criação e visualização de PA liberadas.
- **Intimações sem caso.** Alteração emergencial na caixa de intimação para permitir a resposta sem caso em situações específicas, enquanto a solução definitiva (modelos de cota para inquérito e equívocos do DCP) é desenvolvida.
- **Vinculação de intimações.** Regra inicial para direcionar processos a órgãos específicos, acessada a partir de um caso existente, com personagens do processo (não do caso), cadastro por administrador do órgão e operador de comunicação, histórico visível na tela e logs com usuário e critério usado.
- **Consulta por número de processo.** O site integra a API de consulta de processos e a de órgãos de atendimento, com o de-para do órgão do TJ para o da DPE sem pedir o CPF do assistido.
- **Edição da cota.** O bloqueio de edição de texto é revertido temporariamente, até haver alternativa definitiva.
- **Recuperação de senha.** Segunda opção para enviar ao e-mail pessoal cadastrado, quando o e-mail funcional ainda não tem licença ativa.

## Próximas etapas

- [ ] [Thaiana Lima] Alterar o registro de alertas no Verde: vincular alertas a casos e órgãos e criar a versão da pauta do dia e a visualização da CRC para entrar nas sprints.
- [ ] [Thaiana Lima] Registrar tarefa na sprint: reverter o redirecionamento da caixa de intimação para abrir direto a cota salva.
- [ ] [Thaiana Lima] Pedir à equipe uma lista de produção dos núcleos especializados da capital para o módulo de tutela, para revisão posterior.
- [ ] [Thaiana Lima] Explicar ao Gustavo o ajuste da caixa de intimação, para alinhar a solução técnica.
- [ ] [Thaiana Lima] Escrever as regras da primeira parte do Verde (critérios de vinculação de intimações) e verificar impactos em reuniões futuras.
- [ ] [Thaiana Lima] Analisar o XML de intimação de processos sigilosos, para validar se as informações das partes estão disponíveis antes de tratar as exceções.
- [ ] [Felipe Martins Costa Brito] Propor à Corregedoria o padrão de impedimentos e suspeições, para definir a aprovação e controlar os cadastros.
- [ ] [Anderson Marinovic] Enviar mensagem à Suan para confirmar se as opções "negativa de gratuidade" e "ausência de hipossuficiência" continuam necessárias.
- [ ] [Anderson Marinovic] Reenviar a lista de processos de tutela coletiva para checagem dos dados.
- [ ] [Diogo Leite Mesquita] Repassar à equipe da COS os detalhes das APIs de processos e de órgãos de atendimento, para atualizar o site.
- [ ] [Yann Naylor Francisco] Revisar a parte dos processos: analisar os dados recebidos e como ocorreram as intimações nos casos analisados.
- [ ] [Yann Naylor Francisco] Encaminhar à Thaiana um exemplo de intimação de processo sigiloso sem a parte, quando ocorrer um caso no suporte.
- [ ] [Yann Naylor Francisco] Enviar a listinha de 03/12 ao Gustavo, conforme acordado.
- [ ] [Gustavo Pinto] Pedir à equipe de desenvolvimento a avaliação da reversão temporária do bloqueio de edição da cota e responder no grupo da técnica.

Tarefas do Icaro nesta reunião, se houver: nenhuma atribuída a ele pelo Gemini.

## Relacionado
- [[2026-11-25 - Alinhamento Requisitos Verde]]
- [[2026-10-28 - Alinhamento Requisitos Verde]]
