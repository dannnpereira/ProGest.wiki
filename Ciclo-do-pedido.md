# Ciclo do pedido

O pedido nasce no site (ou no ERP, pelo **Novo orçamento**) e é guardado em `pedidos_cliente`. O campo `status` segue este ciclo:

```mermaid
stateDiagram-v2
    [*] --> AGUARDANDO_APROVACAO : cliente faz o pedido no site
    AGUARDANDO_APROVACAO --> A_FAZER : administrador aprova (aprovado_em)
    AGUARDANDO_APROVACAO --> RECUSADO : administrador recusa (motivo_recusa)
    A_FAZER --> AGUARDANDO_APROVACAO : desfazer aprovação (só se não estiver pago)
    RECUSADO --> AGUARDANDO_APROVACAO : desfazer recusa
    A_FAZER --> EM_PROCESSO : iniciar produção (producao_iniciada_em)
    EM_PROCESSO --> A_FAZER : voltar etapa
    EM_PROCESSO --> ENTREGUE : marcar entregue / retirado (entregue_em)
    ENTREGUE --> EM_PROCESSO : voltar etapa
    RECUSADO --> [*]
    ENTREGUE --> [*]
```

| Status | Onde aparece | Quem move |
|---|---|---|
| `AGUARDANDO_APROVACAO` | ERP › Aprovação | Administrador aprova (em lote) ou recusa com motivo |
| `RECUSADO` | Site mostra o motivo ao cliente | Administrador pode devolver para a fila |
| `A_FAZER` | ERP › Produção e Entregas | Administrador ou funcionário inicia a produção |
| `EM_PROCESSO` | ERP › Produção e Entregas | Marca como entregue ou retirado |
| `ENTREGUE` | Site e ERP | Pode voltar uma etapa em caso de engano |

## Pagamento

O pagamento é independente do status de produção:

- `pago_em` vazio = **conta a receber em aberto** (ERP › Financeiro › Contas a receber).
- Registrar o pagamento (`POST /api/erp/pedidos/{id}/pagamento`) grava `pago_em` e `forma_pagamento` (`PIX`, `BOLETO`, `TED`, `CARTAO`, `DINHEIRO`).
- Um pedido pago não pode voltar para a fila de aprovação.

## Prazo e atraso

`previsao_entrega` define o prazo. No quadro de Produção, pedidos que passaram da previsão sem estar `ENTREGUE` aparecem com alerta de atraso.
