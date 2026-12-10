# Lembretes Automáticos de Agendamento no WhatsApp — Pet Shop

Um fluxo de automação que envia lembretes de agendamento no WhatsApp, entende a resposta do cliente e avisa o dono quando precisa: o lembrete vai 24h antes — e de novo 2h antes —, o cliente responde CONFIRMO, CANCELAR ou REMARCAR, e tudo fica registrado na planilha. Quem confirma, confirma sozinho; quem cancela ou remarca, avisa o dono na hora.

Este repositório é uma **vitrine do projeto**: arquitetura, lógica, testes e resultados. O fluxo executável (JSON do n8n) não é publicado aqui. A solução está em consolidação. Este é o segundo projeto da vitrine — o primeiro é o [Atendente de WhatsApp com IA](./README.md).

## O problema

Salões, clínicas, pet shops e outros negócios que agendam pelo WhatsApp perdem dinheiro com faltas: o cliente esquece o horário, o horário fica vazio e ninguém consegue preencher em cima da hora. Confirmar um por um, ligando ou mandando mensagem, toma o dia de quem atende — e ainda assim alguém escapa.

## A solução

Lembretes automáticos no WhatsApp, de ponta a ponta:

1. O fluxo acorda a cada 30 minutos e lê a agenda do negócio.
2. Um filtro escolhe quem precisa de lembrete: agendamento em 24h (janela de 23 a 25 horas) ou em 2h (janela de 0 a 2 horas), só entre 8h e 20h, sem repetir lembrete e sem lembrar quem cancelou.
3. O lembrete é enviado no WhatsApp com o nome do cliente, o serviço, a data e o horário.
4. O envio é registrado na planilha, para o negócio saber o que já foi lembrado.
5. O cliente responde CONFIRMO, CANCELAR, REMARCAR ou qualquer outra mensagem.
6. A automação entende a resposta: confirmação vai direto; cancelamento e remarcação avisam o dono na hora; qualquer outra mensagem também avisa a equipe, para ninguém ficar sem resposta.
7. Toda resposta é registrada na planilha — quem confirmou, quem cancelou, quem pediu para remarcar.

## Como funciona

**Fluxo (n8n, 16 nós):** gatilho de 30 minutos → leitura da agenda → leitura do log de lembretes → leitura das respostas → filtro → montagem da mensagem → envio no WhatsApp → registro do lembrete → gatilho de resposta → normalização → busca do agendamento → montagem da resposta → resposta no WhatsApp → decisão (precisa do dono?) → aviso ao dono → registro da resposta.

**Regras do filtro:**

- Lembrete de 24h quando o agendamento está a 23–25 horas de distância; lembrete de 2h quando está a 0–2 horas.
- Envio só entre 8h e 20h, no horário de Brasília — o cálculo não depende do fuso do servidor.
- Não repete lembrete já enviado e não lembra quem cancelou.
- Só agendamentos com status válido entram no filtro.

**Respostas (o cliente escreve livremente):**

- "confirmo", "vou sim", "ok", "beleza", "combinado" → CONFIRMAR — a confirmação vai direto, sem incomodar o dono.
- "cancelar", "não vou", "preciso cancelar" → CANCELAR — o dono é avisado na hora, com o cliente, a ação e o agendamento.
- "remarcar", "mudar o horário", "outro dia" → REMARCAR — a automação pede o novo dia e horário e avisa o dono.
- Qualquer outra mensagem → OUTRO — a automação avisa a equipe, para alguém responder.

**Tecnologias:** n8n, Google Sheets (Agenda, Lembretes e Respostas), Telegram para a notificação do dono na demonstração (na versão de venda, é o WhatsApp do dono) e JavaScript nas regras do fluxo (filtro, normalização e montagem das mensagens).

**Demonstração:** como o envio real pelo WhatsApp depende da credencial do cliente, a demonstração usa um fluxo separado, por webhook, com uma página que simula a conversa — o lembrete chega na página, o visitante responde e tudo é registrado na mesma planilha, com o aviso ao dono. A versão de venda mantém os nós reais de WhatsApp.

## Testes

O fluxo foi testado de ponta a ponta, ao vivo, e todos os cenários passaram:

- Filtro ao vivo: com dois agendamentos na agenda, selecionou exatamente um — o de 24h — e montou a mensagem com o nome do negócio.
- Lembrete enviado, com registro na aba Lembretes.
- CONFIRMO: confirmação enviada, registro na aba Respostas e nenhum aviso ao dono (correto).
- CANCELAR: cancelamento enviado, registro na aba Respostas e aviso ao dono com cliente, ação e agendamento.
- REMARCAR: pedido de novo dia e horário, registro na aba Respostas e aviso ao dono.
- Mensagem livre ("quero falar com um atendente"): encaminhada para a equipe, registro na aba Respostas e aviso ao dono.
- Fluxo de demonstração com 3 execuções no n8n, todas com sucesso e nenhum erro — e a decisão "precisa do dono?" avaliada corretamente nos dois sentidos (sim no cancelamento e na remarcação, não na confirmação).

O envio real pelo WhatsApp na versão de venda só acontece com a credencial do cliente — por isso essa parte é validada pela demonstração, com os mesmos textos, as mesmas regras e os mesmos registros.

## Para quais negócios serve

O mesmo modelo funciona para qualquer negócio que agenda pelo WhatsApp: pet shops, salões de beleza, barbearias, clínicas, estúdios e prestadores de serviço. O que muda é a tabela de serviços, os horários e os dados que o negócio precisa coletar — a estrutura (lembrete, resposta, registro e aviso ao dono) é a mesma.

## Acompanhe o projeto

A solução está em consolidação. Para acompanhar o projeto, fale comigo pelo [LinkedIn](https://www.linkedin.com/in/jaimefilho/) ou veja meu [portfólio](https://muse.ai/s/portfolio-jaime-elias-filho-automacoes-oxo6wsh3xzxcpw/4-aIgi_GB7UbQoBubmaeYi--5UZvmEpFgy4NZhUn8gQ).

---

**Autor:** Jaime Elias Filho — Analista de Automação Júnior
**Projeto comercial:** Fluxo Certo — automações com n8n e IA para pequenos negócios
