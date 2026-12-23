# ADR-016: Priorizar WhatsApp Cloud API direta com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- relates to: [ADR-006: Interface de canais de lembrete](ADR-006-interface-de-canais-de-lembrete.md)

## Contexto e problema

O SMS já era usado para lembretes, mas a equipe relatava custo por mensagem e leitura inferior à do WhatsApp. No piloto de julho e agosto com 40 clínicas, a taxa de faltas caiu de 18% para 11%. A equipe explicitou que esse resultado se referia às clínicas do piloto, não à base inteira.

## Opções consideradas

- Manter somente SMS. Preservava o canal anterior, mas mantinha o custo e a menor leitura relatados pela equipe.
- Adotar WhatsApp por meio de um BSP. Dois provedores foram avaliados; acrescentariam uma cobrança por mensagem e mais um intermediário com dados de pacientes.
- Integrar diretamente à Cloud API da Meta, com modelo de mensagem aprovado e uma chamada HTTP por lembrete, mantendo SMS como alternativa.

## Decisão

Tornar WhatsApp o canal principal de lembretes para pacientes com `aceita_whatsapp`. Sem aceite ou quando o envio por WhatsApp falhar, tentar SMS. A cadeia de canais implementa a interface `CanalLembrete` já existente; muda-se a escolha do canal, não o contrato que separa o job das implementações.

## Consequências

- **Positivas:** a equipe relatou pouca alteração no job; quem não aceitou WhatsApp não perde o lembrete por esse motivo. A integração direta evita a taxa e o intermediário adicionais atribuídos aos BSPs avaliados.
- **Negativas:** o envio primário passa a depender do aceite, da API da Meta e de um modelo de mensagem aprovado. O SMS continua necessário para cobrir falta de aceite ou falha de envio.
- A retirada do canal de e-mail em dezembro é um fato posterior. As evidências não demonstram que ela tenha sido decidida junto com a adoção do WhatsApp.

## Evidências

- [#geral, 12/09/2023, 10h00–10h32](../../contexto/slack/geral.md#L85-L100): decisão, limites do piloto, preservação da interface e comparação entre SMS, BSP e API direta.
- `174d1ba2171ab50deb1b0486cb7c47b5e2623919`: [WhatsAppCloud.php](../../app/Lembretes/Canais/WhatsAppCloud.php). `e1dc55ffc4ed867224f84cf2c1d29d423871706f`: [migração de aceite](../../database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php).
- `16d93d2f5ca9cd398f70e06a17c8811a35c29fab`: [CanalComFallback.php](../../app/Lembretes/CanalComFallback.php), [FabricaDeCanais.php](../../app/Lembretes/FabricaDeCanais.php) e [config/lembretes.php](../../config/lembretes.php). `0e38e8f2ddfe90b42f1230dd6fed3175a4699a93`: [CanalComFallbackTest.php](../../tests/Unit/CanalComFallbackTest.php).
- `5b4aca3d6165cd03e1c2420f945091cd2bd2686f`: remoção posterior de `app/Lembretes/Canais/EmailCanal.php`.

## Needs Input

O rastro não traz a taxa de faltas após a expansão para todas as clínicas, nem os valores por mensagem da comparação com SMS e BSPs.
