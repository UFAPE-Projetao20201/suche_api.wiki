![Suche](https://i.imgur.com/YR8fRkP.png)

## Avaliar Evento

***

**Rota**

POST -> `/rate`

**Envio**

*Header*: 

    Authorization -> “Bearer TOKEN DE AUTENTICAÇÃO”

*Body:*

       '{ "rate": { "user": "60e0b23c049e8d0e37ca06f0",
                    "security": 3,
                    "quality": 1,
                    "faithfulness": 2 
                  } 
          "eventID": "60d47f28d3482301515c8075"}'

**Retorno** 

(Status 201): Evento e Avaliação

***