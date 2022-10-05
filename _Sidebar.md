**Disclaimer:** Erros de mensagens em DLQ podem serem resolvidos em horário comercial

## Possíveis impactos

Não processamento de comandos no sistema, que podem impactar em partes fundamentais do produto como averbação de garantias, atualização e baixa.

## Contexto

Mensagens que não conseguiram serem processadas são enviadas para a DLQ.

## Possíveis causas

Mensagens que não poderem serem entregues a um receptor ou que não puderam serem processadas são enviadas para a Dead Letter.

## Plano de ação

1.  Contactar o time de garantias através do canal no [slack](https://stonepgto.slack.com/archives/C0168M54Z0X) ou mencionandl o @credit_garantia no canal [#credit_all](https://stonepgto.slack.com/archives/CHGN75U82) informando qual o tópico está com mensagens na DLQ.
2.  Passos para o atuante do time de garantia:
    1.  Identificar qual fila está com mensagens na DLQ
    2.  Identificar causa:
        1.  Analisar erros e logs no New Relic que possam informar o motivo das mensagens estarem indo para a DLQ.
        2.  Caso não seja identificado o motivo, contactar o time de SRE para ver o conteúdo da mensagem, analisar e tentar identificar a causa.
            1.  Em caso de identificação e solução do motivo, o SRE poderá tentar reprocessar as mensagens.
            2.  Em alguns casos podem haver mensagens que foram para a DLQ e que realmente deveria ter ocorrido dessa forma e as mensagens poderão serem removidas.

## Responsáveis pela monitoria

Time de desenvolvimento do **receivables-warranties**

Canal Slack: [#](https://stonepgto.slack.com/archives/C0168M54Z0X)**[credit-recovery-receivables-warranties](https://stonepgto.slack.com/archives/C0168M54Z0X)** - [Política de Escala no PagerDuty](https://stone.pagerduty.com/schedules#PY6GBHO).

## Responsáveis pela correção manual

Time de desenvolvimento do **receivables-warranties** junto de alguém do time de SRE.

Canal Slack: [#](https://stonepgto.slack.com/archives/C0168M54Z0X)**[credit-recovery-receivables-warranties](https://stonepgto.slack.com/archives/C0168M54Z0X)** - [Política de Escala no PagerDuty](https://stone.pagerduty.com/schedules#PY6GBHO).