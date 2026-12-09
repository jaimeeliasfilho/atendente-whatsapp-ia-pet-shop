# Atendente de WhatsApp com IA — Pet Shop

Um agente de inteligência artificial que atende clientes de pet shop no WhatsApp 24 horas por dia: apresenta serviços e preços, faz agendamentos, responde dúvidas e chama um atendente humano quando precisa. Cada agendamento cai direto na agenda e no CRM, o dono é avisado na hora e um dashboard mostra tudo ao vivo.

Este repositório é uma **vitrine do projeto**: arquitetura, lógica, testes e resultados. O fluxo executável (JSON do n8n) não é publicado aqui — a implantação completa é configurada para cada cliente. A solução está em consolidação, com lançamento comercial previsto para janeiro de 2027.

## O problema

Pet shops e outros negócios que agendam pelo WhatsApp perdem clientes quando ninguém responde fora do horário comercial — ou quando a resposta demora. A agenda fica no papel ou na cabeça de alguém, e ninguém sabe quantos agendamentos entraram no dia.

## A solução

Um atendente de IA no WhatsApp que funciona de ponta a ponta:

1. O cliente chama no WhatsApp e escolhe o serviço (banho, tosa, hidratação, unhas e ouvidos).
2. O agente confirma o horário, pergunta o dia e coleta os dados (nome do pet, porte e tutor).
3. O agendamento é registrado automaticamente na **agenda** e no **CRM** (Google Sheets).
4. O dono recebe uma **notificação na hora** a cada agendamento, dúvida ou pedido de atendente humano.
5. Um **dashboard** mostra ao vivo o último atendimento, os contadores do dia e a agenda ordenada por horário, com as vagas de cada horário.

## Como funciona

**Fluxo (n8n, 15 nós):** Webhook → regras (máquina de estados) → IA para dúvidas (OpenRouter) → registro em Agenda e CRM → notificação ao dono → dashboard.

**Máquina de estados:** `INICIO → SERVICO → HORARIO → DATA → DADOS → CONFIRMAR`

- Em qualquer etapa, digitar `0` volta ao **menu principal** — e todas as mensagens lembram isso ao cliente.
- A data pode ser "hoje", "amanhã" ou `DD/MM`. Datas passadas ou inválidas (ex.: 31/02) são recusadas.
- O horário é validado: funcionamento das 9h às 18h, em intervalos de 30 minutos, e o serviço precisa caber antes do fechamento (ex.: uma tosa de 2h não pode começar às 17:00).
- Os dados aceitam vários separadores (`|`, `/`, `,`, `-` ou só espaço), e nomes com mais de uma palavra funcionam.
- Dúvidas (preço, horário, serviços) vão para o agente de IA, que responde só com base na tabela do negócio — sem inventar preço, horário ou serviço. Se o cliente pedir um humano, o atendente é avisado.
- A confirmação mostra o resumo completo (pet, tutor, serviço, data, horário e preço) antes de fechar.

**Serviços e preços (Pet Shop Amigo Fiel, demonstração):**

| Serviço | Duração | P | M | G |
|---|---|---|---|---|
| Banho | 45 min | R$ 60 | R$ 80 | R$ 110 |
| Banho e Tosa Higiênica | 1h30 | R$ 90 | R$ 120 | R$ 160 |
| Tosa Completa | 2h | R$ 120 | R$ 160 | R$ 210 |
| Banho + Hidratação | 1h15 | R$ 100 | R$ 130 | R$ 180 |
| Corte de Unhas + Limpeza de Ouvidos | 30 min | R$ 35 | R$ 45 | R$ 55 |

**Tecnologias:** n8n, OpenRouter (modelo gratuito para a demonstração), Google Sheets (Agenda e CRM), Telegram para a notificação do dono na demonstração (na versão de venda, é o WhatsApp do dono) e JavaScript nas regras do fluxo.

## Testes

O fluxo foi testado de ponta a ponta, ao vivo, e todos os cenários passaram:

- Agendamento completo com data (hoje, amanhã e data digitada), com registro em Agenda, CRM e notificação
- Dúvida respondida pela IA, com a lista de serviços no final da resposta
- Pedido de atendente humano, com notificação e registro no CRM
- Data inválida (31/02) e data passada recusadas
- Horário que não cabe no serviço recusado (tosa de 2h às 17:00)
- Digitar `0` no meio do agendamento volta ao menu principal
- Responder `NÃO` na confirmação cancela sem registrar nada
- Mensagem comum ("oi") não suja o CRM
- Notificação ao dono sem o rodapé automático do n8n

## Dashboard

O painel lê a Agenda e o CRM que a automação atualiza e mostra, com atualização automática:

- Último atendimento em destaque (o de data mais recente)
- Alerta quando há cliente aguardando atendente
- Contadores do dia: agendamentos confirmados, dúvidas respondidas e aguardando atendente
- Agenda do dia ordenada por horário, com as vagas de cada horário (3 vagas por horário, 9h às 18h)
- Atendimentos recentes do CRM

## Para quais negócios serve

O mesmo modelo funciona para qualquer negócio que agenda pelo WhatsApp: pet shops, salões de beleza, barbearias, clínicas, estúdios e prestadores de serviço. O que muda é a tabela de serviços, os horários e os dados que o negócio precisa coletar — a estrutura (atendimento, agendamento, CRM, notificação e dashboard) é a mesma.

## Lançamento

A solução está em consolidação, com lançamento comercial previsto para janeiro de 2027. Para acompanhar o projeto, fale comigo pelo [LinkedIn](https://www.linkedin.com/in/jaimefilho/) ou veja meu [portfólio](https://muse.ai/s/portfolio-jaime-elias-filho-automacoes-oxo6wsh3xzxcpw/4-aIgi_GB7UbQoBubmaeYi--5UZvmEpFgy4NZhUn8gQ).

---

**Autor:** Jaime Elias Filho — Analista de Automação Júnior
**Projeto comercial:** Fluxo Certo — automações com n8n e IA para pequenos negócios
