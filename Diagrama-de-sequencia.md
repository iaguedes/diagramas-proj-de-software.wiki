```mermaid
sequenceDiagram

participant Assinante
participant Sistema
participant ServicoSMS
participant ServicoPagamento
participant Operadora

Assinante->>Sistema: Informar celular
Sistema->>ServicoSMS: Enviar código
ServicoSMS-->>Assinante: Código SMS
Assinante->>Sistema: Informar código
Sistema->>Sistema: Validar código

Sistema->>Assinante: Exibir planos
Assinante->>Sistema: Selecionar plano

Sistema->>Assinante: Exibir produtos
Assinante->>Sistema: Escolher produtos

Assinante->>Sistema: Informar endereço

Assinante->>Sistema: Informar pagamento
Sistema->>ServicoPagamento: Processar pagamento
ServicoPagamento->>Operadora: Validar pagamento
Operadora-->>ServicoPagamento: OK

ServicoPagamento-->>Sistema: Pagamento aprovado
Sistema-->>Assinante: Confirmação + protocolo
```
