```mermaid
classDiagram

class Assinante {
  id
  nome
  celular
}

class Assinatura {
  id
  status
  protocolo
}

class Plano {
  id
  nome
  preco
  quantidadeItens
}

class Cesta {
  id
  status
  total
}

class ItemCesta {
  quantidade
}

class Produto {
  id
  nome
  tipo
}

class Endereco {
  rua
  numero
  bairro
  cep
}

class Pagamento {
  id
  valor
  status
}

class CartaoCredito {
  numero
  nome
  validade
  cvv
}

Assinante "1" --> "1" Assinatura
Assinatura "1" --> "1" Plano
Assinatura "1" --> "1" Cesta
Cesta "1" --> "*" ItemCesta
ItemCesta "*" --> "1" Produto
Assinatura "1" --> "1" Endereco
Assinatura "1" --> "1" Pagamento
Pagamento "1" --> "1" CartaoCredito
```
