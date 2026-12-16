# Mapeamento Omie — o que o catálogo precisa

Operações da API da Omie conferidas no catálogo oficial em 16/12/2026. Os **campos exatos de resposta ainda precisam ser validados** com uma chamada real (ver `PENDENCIAS.md`).

Todas as chamadas: `POST https://app.omie.com.br/api/v1/<endpoint>` com `call`, `app_key`, `app_secret` e `param`.

## Leitura (seguro)

| Necessidade | Endpoint | Call | Observação |
|---|---|---|---|
| Lista de itens | `geral/produtos/` | `ListarProdutos` | Paginado. Filtrar os itens da Aliance (critério a descobrir) |
| Detalhe do item + fotos | `geral/produtos/` | `ConsultarProduto` | Identificar por `codigo_produto` (código interno da API). Confirmar se as imagens vêm aqui |
| Características do item (cor, tamanho…) | `geral/prodcaract/` | `ListarCaractProduto` | |
| Tabelas de preço | `produtos/tabelaprecos/` | `ListarTabelasPreco` / `ConsultarTabelaPreco` | Descontos próprios da Aliance provavelmente estão aqui (hipótese) |
| Preço por item numa tabela | `produtos/tabelaprecos/` | `ListarTabelaItens` | |
| Dados do cliente | `geral/clientes/` | `ConsultarCliente` | Tabela de preço e vendedor do cadastro |
| Vendedores | `geral/vendedores/` | `ListarVendedores` | Equipe PJ da KMNO |
| Última compra | `produtos/pedido/` | `ListarPedidos` / `ConsultarPedido` | Filtrar por cliente, pegar o mais recente |
| Status do Pix | `financas/pix/` | `ObterStatusPix` / `ObterPix` | "o pix foi pago?" |
| Banco integra Pix? | `geral/bancosintegracoes/` | `ListarIntegracoesBanco` | Checar antes de depender do Pix |

## Escrita (REAL e imediata — só com autorização do Lucas)

| Necessidade | Endpoint | Call | Observação |
|---|---|---|---|
| Criar pedido | `produtos/pedido/` | `IncluirPedido` | Tabela de preço = a do cadastro do cliente (mesma regra decidida no Chat Levits) |
| Gerar cobrança Pix | `financas/pix/` | `GerarPix` | Gera cobrança com código de leitura (QR/copia-e-cola) |

## Regras

- Sempre identificar produto por `codigo_produto` (interno), nunca pelo `codigo` de tela — este pode mudar.
- Respeitar o limite de requisições da Omie: cachear catálogo/preços no Supabase e sincronizar, não consultar a Omie a cada clique do cliente.
- Webhook da Omie pra pagamento do Pix: "provavelmente existe" segundo o Lucas — **não confirmado**.
