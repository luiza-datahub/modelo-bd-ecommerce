# Modelo de Banco de Dados - E-commerce

## Descrição
Este banco de dados foi projetado para gerenciar operações de um sistema de e-commerce, contemplando cadastro de clientes (Pessoa Física ou Jurídica), vendedores, fornecedores, produtos, pedidos, pagamentos e entregas. O modelo garante que cada cliente possua apenas um documento (CPF ou CNPJ), suporte a múltiplas formas de pagamento e rastreamento detalhado das entregas.

## Estrutura do Modelo 

### 1. Terceiro - Vendedor
- **idTerceiro** (PK)
- **Razão social** (VARCHAR)
- **Local** (VARCHAR)
- Relacionamento 1:N com **Produtos por vendedor**.

### 2. Produto
- **idProduto** (PK)
- **Categoria** (VARCHAR)
- **Descrição** (VARCHAR)
- **Valor** (FLOAT)
- Relacionamento N:N com **Fornecedor** (via *Fornecendo um produto*).
- Relacionamento N:N com **Pedido** (via *Relação de produto/pedido*).

### 3. Fornecedor
- **idFornecedor** (PK)
- **Razão social** (VARCHAR)
- **CNPJ** (VARCHAR)
- Relacionamento N:N com **Estoque** (via *Fornecedor_has_Estoque*).

### 4. Estoque
- **idEstoque** (PK)
- **Local** (VARCHAR)

### 5. Pedido
- **idPedido** (PK)
- **Status do pedido** (VARCHAR)
- **Descrição** (VARCHAR)
- **Frete** (FLOAT)
- **Cliente_idCliente** (FK)
- Relacionamento 1:1 com **Entrega**.

### 6. Cliente
- **idCliente** (PK)
- **Nome** (VARCHAR)
- **Endereço** (VARCHAR)
- Relacionamento 1:1 com **Documento**.
- Relacionamento N:N com **Formas de pagamento** (via *Pagamento cliente*).
- Relacionamento 1:N com **Pedido**.

### 7. Documento
- **idDocumento** (PK)
- **Tipo documento** (VARCHAR) – Pode ser "CPF" ou "CNPJ".
- **Numero documento** (VARCHAR) – Número do CPF ou CNPJ.
- **Cliente_idCliente** (FK)
- Relacionamento 1:1 com **Cliente**.

### 8. Formas de pagamento
- **idFormasDePagamento** (PK)
- **Tipo de pagamento** (VARCHAR) – Ex.: Cartão de crédito, PIX, Boleto.

### 9. Pagamento cliente
- **FormasDePagamento_idFormasDePagamento** (FK)
- **Cliente_idCliente** (FK)
- Relacionamento N:N entre Cliente e Formas de pagamento.

### 10. Entrega
- **idEntrega** (PK)
- **Código rastreio** (DOUBLE)
- **Situação** (VARCHAR)
- **Pedido_idPedido** (FK)
- Relacionamento 1:1 com **Pedido**.
