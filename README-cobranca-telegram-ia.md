# Régua de Cobrança e Lembretes de Pagamento (Pix/boleto) — Pet Shop

Um fluxo de automação que cobra com cordialidade e memória: lê as contas em aberto a cada 30 minutos, envia o lembrete na etapa certa da régua — 3 dias antes, no vencimento, 1 a 3 dias de atraso e 7 a 14 dias de atraso — com o Pix copia e cola já na mensagem, entende a resposta do cliente e avisa o dono só quando precisa. Quem pede segunda via recebe o Pix de novo na hora, sem incomodar o dono; quem diz que pagou ou pede para falar com um atendente aciona a equipe.

O fluxo foi construído e testado de ponta a ponta no **Telegram**. O canal é um detalhe de implantação: os nós de mensagem podem ser substituídos pelo **WhatsApp** — mesmos textos, mesmas regras, mesma memória — que é onde o cliente do pequeno negócio brasileiro já está.

Este repositório é uma **vitrine do projeto**: arquitetura, lógica, testes e resultados. O fluxo executável (JSON do n8n) não é publicado aqui. A solução está em consolidação. Este é o terceiro projeto da vitrine — o primeiro é o [Atendente de WhatsApp com IA](./README.md) e o segundo, os [Lembretes Automáticos de Agendamento](./README-lembretes-whatsapp-ia.md).

## O problema

Negócios que vendem a prazo ou cobram mensalidade perdem dinheiro quando o cliente simplesmente esquece de pagar. Cobrar na mão é constrangedor, toma tempo de quem atende e ainda assim muita conta escapa — e cada conta esquecida é dinheiro que já era do negócio, preso por falta de um lembrete na hora certa. Para um negócio real, isso significa caixa imprevisível, equipe interrompida para cobrar e cliente constrangido que pode não voltar.

## A solução

Uma régua de cobrança automática, de ponta a ponta:

1. O fluxo acorda a cada 30 minutos e lê três memórias na planilha: as contas em aberto, os envios já feitos e as respostas já recebidas.
2. Um filtro cruza as três e libera só quem deve receber cobrança agora: conta com status Aberto, na etapa certa, sem repetir etapa já enviada, sem cobrar quem já avisou que pagou, e só entre 8h e 20h (horário de Brasília).
3. A mensagem é montada com o tom certo para cada etapa, cordial e sem ameaça, com o Pix copia e cola ou o link de pagamento já incluído.
4. O envio é registrado na planilha, para a régua nunca repetir a mesma etapa para o mesmo cliente.
5. O cliente responde livremente: "segunda via", "já paguei", "quero falar com o atendente" ou qualquer outra mensagem.
6. A automação entende a resposta: segunda via reenvia o código Pix na hora, sozinha; "já paguei" agradece e avisa o dono para conferir e dar baixa; pedido de atendente e mensagens não entendidas chamam a equipe.
7. Toda resposta é registrada na planilha — e é esse registro que fecha o ciclo, porque a régua consulta as respostas para não cobrar quem já pagou.

Passou de 14 dias de atraso, a régua automática para e o caso vai para o dono resolver pessoalmente: cobrança automática tem limite, para não virar assédio. Entre o ATRASO1 e o ATRASO7 há dias de silêncio de propósito — a régua espaça, não cobra todo dia.

## Como funciona

**Fluxo (n8n, 16 nós):** gatilho de 30 minutos → leitura das contas → leitura do log de envios → leitura das respostas → filtro da régua → montagem da mensagem → envio no Telegram → registro do envio → gatilho de resposta → normalização → busca da conta do cliente → montagem da resposta → resposta no Telegram → decisão (precisa do dono?) → aviso ao dono → registro da resposta.

Na implantação em um negócio real, os nós de envio e recebimento do Telegram são substituídos pelos nós do WhatsApp, com a credencial do próprio negócio. Nada muda nas regras, nos textos ou nos registros.

**A régua (etapas):**

- **ANTES** — 3 dias antes do vencimento: lembrete amigável.
- **DIA** — no dia do vencimento.
- **ATRASO1** — 1 a 3 dias de atraso: aviso cordial, com o Pix de novo na mensagem.
- **ATRASO7** — 7 a 14 dias de atraso: pergunta se aconteceu algum problema e oferece ajuda ou um novo prazo.
- Depois de 14 dias: a automação para e deixa com o dono.

**Respostas (o cliente escreve livremente):**

- "paguei", "já paguei", "transferi", "pix feito", "comprovante" → PAGO — agradece e avisa o dono para conferir o pagamento e dar baixa.
- "segunda via", "reenvia", "não recebi", "boleto", "link" → SEGUNDA VIA — reenvia o código Pix na hora, sem incomodar o dono.
- "atendente", "quero falar", "humano", "pessoa" → ATENDENTE — diz que chamou a equipe e avisa o dono.
- Qualquer outra mensagem → OUTRO — também avisa o dono, porque o que a automação não entende precisa de olho humano.

A ordem da classificação importa: PAGO é testado primeiro — "já paguei, me manda o comprovante" vale como pagamento, não como pedido de documento.

**Tecnologias:** n8n, Google Sheets (Contas, Envios e Respostas), JavaScript nas regras do fluxo (filtro da régua, classificação das respostas e montagem das mensagens) e Telegram na versão testada — substituível por WhatsApp na implantação, com os mesmos textos, as mesmas regras e os mesmos registros.

## Testes

O fluxo foi testado ao vivo, de ponta a ponta, no Telegram, e todos os cenários passaram:

- Cobrança da etapa DIA enviada e registrada na aba Envios, com nome, descrição, valor e vencimento vindos da planilha.
- "Segunda via": o Pix foi reenviado na hora, sem notificação ao dono (correto) — a decisão "precisa do dono?" foi corrigida e retestada ao vivo até barrar direitinho.
- "Já paguei": agradecimento ao cliente, notificação ao dono para conferir e dar baixa, e registro na aba Respostas.
- "Quero falar com o atendente": resposta chamando a equipe e notificação ao dono com a ação ATENDENTE.
- Depois do "já paguei", a régua parou de cobrar a conta de teste, como manda o filtro.

O envio pelo WhatsApp na implantação usa a credencial do próprio negócio — por isso a validação foi feita no Telegram, com os mesmos textos, as mesmas regras e os mesmos registros.

## Para quais negócios serve

Qualquer negócio que cobra todo mês: pet shops com mensalidade de banho, salões e clínicas com pagamento parcelado, prestadores de serviço recorrente, escolas e cursos com mensalidade, locadores e quem vende a prazo. O que muda é a tabela de contas e os textos — a estrutura (régua, memória, resposta automática e aviso ao dono) é a mesma.

## Acompanhe o projeto

A solução está em consolidação. Para acompanhar o projeto, fale comigo pelo [LinkedIn](https://www.linkedin.com/in/jaimefilho/) ou veja meu [portfólio](https://muse.ai/s/portfolio-jaime-elias-filho-automacoes-oxo6wsh3xzxcpw/4-aIgi_GB7UbQoBubmaeYi--5UZvmEpFgy4NZhUn8gQ).

---

**Autor:** Jaime Elias Filho — Analista de Automação Júnior
**Projeto comercial:** Fluxo Certo — automações com n8n e IA para pequenos negócios
