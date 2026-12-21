# canatr-alertas

Repositório só de alertas do CANATR. Não tem código, segredo do site nem cópia de dados.

- `Alerta do site`: disparado pelo robô do WhatsApp quando o site cai ou volta. Falha de propósito para o GitHub mandar e-mail.
- `Vigia do robô`: todo dia às 7h de Cuiabá confere a página pública /monitor do robô; falha (e manda e-mail) se o robô ou a monitoração pararem.

Os dois fluxos têm `permissions: {}`. Modelos de origem: `robo-whatsapp/alertas/` no repositório do CANATR (P04).

## Token do robô
Vencimento do token fino atual: (anotar aqui ao criar; renovar a cada 50 dias, o que também mantém o vigia ligado).
