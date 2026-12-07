---
tipo: reuniao
data: 2026-12-03
hora: "14:00"
convidados:
  - Diogo Leite Mesquita
  - Icaro Luiz Albar Eduardo
  - Yann Naylor Francisco
  - Camila Maura Moreira da Silva
falaram:
  - Diogo Leite Mesquita
  - Yann Naylor Francisco
  - Camila Maura Moreira da Silva
projeto: Maria
fonte: "Anotações do Gemini (e-mail de 03/12)"
tags:
  - reuniao
  - planejamento
  - 2027
---

# Projetos prioritários 2027

> Ata gerada automaticamente pelo Gemini; pode conter erros. Transcrição: [[2026-12-03 - Projetos prioritários 2027 (transcrição)]].

## Resumo

Integração com o eproc (risco de segurança ao fornecer credenciais sem contrato) e planejamento dos projetos de 2027, com foco em segurança. O cronograma de projetos está na versão V17.

- **Maria em 2027:** novos fluxos (saúde complementar e violência doméstica); análise de sentimento e detecção de violência doméstica ficam para a fase 3; engajamento no pré-atendimento em 14%; petições automatizadas dependem de padronização (autonomia dos defensores e exigências por região).
- **Observabilidade:** o visor será implementado começando pela Maria.
- **Deploy:** proposta de blue-green com 10% do tráfego para as novidades e migração do restante após validar a estabilidade. Gargalos de homologação atrasam entregas; avaliar testes automatizados.
- **Segurança:** adotar NIST (e CIS Controls); disaster recovery para aplicações críticas; política de ciclo de vida de dados no S3.
- **Integrações:** STF em validação; PDPJ com previsão estendida até o fim de 2027; tutela coletiva exigirá sprints adicionais.
- **Ambiente web do assistido:** proposta de ambiente web restrito no site da Defensoria, útil como canal de contingência; complexidade para equivaler à experiência do aplicativo.
- **Capacitação e eventos:** aulão mensal sobre o Verde; programação de treinamentos do Via; plano de capacitação anual (planilha enviada pelo BRH); proposta do DefTech Rio e agenda de eventos de inovação.
- **Reunião geral do dia 15, às 14h** (sala emprestada na FU): pitch de 5 minutos por coordenador e 15 minutos de debate; haverá confraternização.

## Decisões

- Interromper temporariamente o envio automático ao eproc; envio manual pelos usuários (acatado pelo Dr. Anderson). O fornecimento de credenciais exige liberação prévia do range de IP pelo TJ.
- Proposta de projetos de 2027: frentes internas e melhorias/novos fluxos da Maria.
- Adotar o framework NIST.
- Treinamento mensal (aulão) sobre o Verde.
- Criar agenda de eventos de inovação para 2027.
- Política de ciclo de vida de dados no S3.
- Antecipar e executar o plano de capacitação no próximo ano.
- Precisa de mais conversa: petições automatizadas a partir do pré-atendimento via Maria.

## Próximas etapas
Crie uma nota por tarefa em `11 Tarefas` (Modelo - Tarefa) com `origem` apontando para esta reunião.

Pendências apontadas pelo Gemini (ainda sem nota de tarefa):

- [ ] [Yann Naylor Francisco] Solicitar ao TJ a liberação do range de IP.
- [ ] [Yann Naylor Francisco] Detalhar à equipe os fluxos e protótipos do avisos Verde.
- [ ] [Yann Naylor Francisco] Preparar o pitch de 5 minutos sobre as entregas de 2026 e solicitar a sala na FU.
- [ ] [Camila Maura Moreira da Silva] Assumir o papel de PO da Maria.
- [ ] [Camila Maura Moreira da Silva] Alinhar com o Felipe o fluxo de homologação e itens pendentes em produção.
- [ ] [Camila Maura Moreira da Silva] Visitas de campo (CRC, ônibus itinerante, núcleo de atendimento).
- [ ] [Camila Maura Moreira da Silva] Compartilhar a apresentação de segurança e alinhar com Yann e Nicole.
- [ ] [Camila Maura Moreira da Silva] Pedir à COP nova reunião sobre o modelo de privacidade.
- [ ] [Camila Maura Moreira da Silva] Propor a programação de treinamentos do Via; conversar sobre a ferramenta de gestão de projetos, a integração dos precatórios e a tutela coletiva (Anderson e Fábio).
- [ ] [Camila Maura Moreira da Silva] Compartilhar a planilha de capacitação; convidar o Anderson para a reunião do dia 15.
- [ ] [Sem responsável] Estudo de viabilidade de saúde complementar e violência doméstica na Maria.
- [ ] [Sem responsável] Implementar o visor de observabilidade, começando pela Maria.
- [ ] [Sem responsável] Propor a agenda de eventos de inovação de 2027.
- [ ] [Sem responsável] Conversa técnica entre COP e Irã sobre a gestão de produtividade do Verde.

Tarefas do Icaro nesta reunião: nenhuma atribuída a ele pelo Gemini.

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
- [[Maria - atendimento automatizado]]
- [[2026-10-28 - Alinhamento Requisitos Verde]]
