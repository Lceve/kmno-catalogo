# Pendências — kmno-catalogo

Atualizar sempre que algo for decidido ou resolvido. Itens resolvidos saem daqui e viram entrada no `DIARIO.md`.

## Decisões em aberto (precisam do Lucas)

1. **Infra**: projeto totalmente à parte (VPS + Supabase próprios) ou usa a VPS e o Supabase "KMNO CRM" do Chat Levits?
2. **Stack**: linguagem/framework do front e do back ainda não escolhidos. (Hipótese: seguir o padrão do Chat Levits, TypeScript, mas **não confirmado**.)
3. **Domínio/URL** do catálogo (ex.: algo em `kmno.cloud`) — não definido.
4. **Empresa Omie de origem** dos dados da Aliance (KMNO, Novah ou RT) — confirmar onde está o cadastro da Aliance.
5. **Aviso de frete ao cliente**: como dispara (automático "se possível") — ver durante o desenvolvimento.
6. **Outros clientes PJ** terão área própria igual à Aliance? Não confirmado.
7. **Frete fora do escopo?** Em 30/11 o frete saiu do escopo do CRM do Chat Levits ("não é nós que decide"). Confirmar se isso afeta este projeto. (Hipótese, não confirmado.)

## Tarefas de levantamento (dá pra fazer já, só leitura)

- [ ] Achar o cadastro da Aliance na Omie e anotar: código do cliente, vendedor, tabela de preço/descontos.
- [ ] Listar os itens "só da Aliance" e ver como estão marcados na Omie (família? característica? tabela de preço?).
- [ ] Conferir se as fotos dos itens vêm pela API (`ConsultarProduto` → campo de imagens) e em que formato.
- [ ] Ver um pedido antigo da Aliance via API pra montar o botão "última compra".
- [ ] Conferir se a conta da empresa tem integração de Pix ativa (`ListarIntegracoesBanco`).
- [ ] Ver se as tabelas `omie_produtos` / `omie_tabela_preco_itens` do Supabase "KMNO CRM" já têm os dados da Aliance (só leitura).

Tudo acima é **somente leitura**. Nada de incluir/alterar na Omie.
