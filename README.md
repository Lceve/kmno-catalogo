# kmno-catalogo

Catálogo + carrinho simples pra cliente PJ fazer pedido sozinho, pelo celular, sem precisar conversar com vendedor nem com IA.
Apelido interno: **"ifood"** (só inspiração de nome; não tem integração com iFood nem com Anota Aí).

> Status: **desenho / pré-desenvolvimento** — nenhum código ainda.
> Escopo inicial: **só o ambiente Aliance** (cliente focado em academias).

---

## Fluxo do cliente (pensado pra usar com uma mão só)

1. Cliente faz login numa aba simples (cadastro próprio do sistema, salva o usuário).
2. Entra na área da Aliance: itens, imagens e vendedores dela.
3. Rola a lista de itens com foto.
4. Clica no item → abre galeria de fotos + seletor de quantidade (`- 0 +`), estilo Shopee. O `+` adiciona ao carrinho.
5. Botão **"última compra"**: joga no carrinho os itens do último pedido.
6. Sistema gera a cotação e envia o resumo do pedido no WhatsApp do cliente (frete, pagamento, rastreio).

## Decisões já tomadas

| Tema | Decisão |
|---|---|
| Dados | Omie + Supabase (mesmo padrão dos outros projetos). Empresa de origem dos dados (KMNO/RT/Novah) definida conforme a necessidade |
| Aliance na Omie | Já tem cadastro completo: itens próprios, vendedor responsável, galeria de fotos, descontos próprios |
| Vendedores | Equipe PJ da KMNO (mesma Externo-PJ do funil do Chat Levits) |
| WhatsApp | Z-API (já contratado) |
| Pagamento | Link Pix da Omie (provavelmente com webhook). O sistema **não** guarda dado de cartão |
| Frete | Frete Barato (já em uso) |
| Login | Aba de login simples com cadastro próprio — não depende de buscar o cliente na Omie na hora do login |

## Em aberto

- **Infra**: projeto totalmente à parte (VPS + Supabase próprios) ou usa a VPS e o Supabase do Chat Levits ("KMNO CRM")? → decidir depois.
- **Aviso de frete ao cliente**: ainda não existe; ideia é ser automático "se possível".
- **Outros clientes PJ**: não confirmado se vão ganhar área própria igual à Aliance.

## Próximos passos

1. Fechar a decisão de infra (à parte x junto do Chat Levits).
2. Mapear quais dados da Omie a Aliance precisa (itens, fotos, descontos, vendedores, histórico de pedidos).
3. Modelo de dados no Supabase.
4. Protótipo da tela de catálogo + carrinho.
