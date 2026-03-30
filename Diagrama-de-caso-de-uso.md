
```mermaid
flowchart LR

A[Assinante] --> B((Validar celular))
A --> C((Selecionar plano))
A --> D((Escolher produtos))
A --> E((Informar endereço))
A --> F((Realizar pagamento))

F --> G((Confirmar assinatura))

H[Operadora de Cartão] --> F
```
