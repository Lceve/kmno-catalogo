# CLAUDE.md — kmno-catalogo

Leia este arquivo inteiro antes de qualquer ação. Depois leia `DIARIO.md` (o que já aconteceu), `PENDENCIAS.md` (o que está em aberto) e `docs/MAPEAMENTO-OMIE.md`.

## O que é

Catálogo + carrinho pra cliente PJ fazer pedido sozinho pelo celular (apelido interno "ifood"). Primeiro e único cliente por enquanto: **Aliance** (academias). Detalhes do fluxo e decisões no `README.md`.

**Status: pré-desenvolvimento. Nenhum código ainda. A stack NÃO foi escolhida** — não comece a programar sem o Lucas confirmar a stack e a decisão de infra (ver `PENDENCIAS.md`).

## Quem manda

- **Lucas (Ceve)** é o responsável 100% pelo projeto. Toda mudança passa pela validação dele.
- Cesar e Ricardo são os donos da KMNO/Novah/RT (aprovam mudanças nos sistemas deles). Edgar é o dono da Levits BPO.

## Regras de trabalho (obrigatórias)

1. **Qualquer dúvida, por menor que seja: pergunte antes.** Nunca assuma.
2. **Diga o que vai fazer ANTES de fazer.**
3. Se uma mudança mexe em mais de um lugar de um arquivo, peça permissão e explique o que e como vai mudar.
4. **Nunca invente decisão, valor ou regra.** Se não foi dito pelo Lucas, marque como "não confirmado" ou "hipótese".
5. **Decisão mais recente vence.** Se o `DIARIO.md` tiver duas decisões sobre o mesmo assunto, vale a de data mais nova.
6. Quando precisar de uma ação do Lucas, passe só o comando/passo direto, sem enrolação.
7. Comandos em VPS sempre com `sudo`.
8. Não peça pra dar F5 / Ctrl+Shift+R, só como último recurso.
9. Ao final de toda sessão com decisão, bug ou progresso relevante: adicione uma entrada no **topo** do `DIARIO.md` no formato `**[DD/MM/AAAA]** — o que foi feito/decidido` e atualize o `PENDENCIAS.md`. Inclua esses arquivos no mesmo commit.

## Cuidados críticos (já deram problema em outros projetos)

- **Supabase: confirme o projeto pelo NOME/ref antes de rodar SQL.** Existem vários parecidos na mesma org: RT, KMNO, Novah ("FINANCEIRO KMNO / Banco de dados BLUE LINE"), o mart consolidado, "KMNO CRM" (Chat Levits, ref `fkolckrtazaajjcvjmnj`) e BD_EXCIA. Já aconteceu de migration ir pro projeto errado.
- **VPS: confirme em qual VPS/domínio/processo o serviço vive** antes de qualquer patch. Na VPS Hostinger `srv1817879` rodam etiquetas, cadastro e faturador (pm2). O Chat Levits roda em Docker em `/opt/chat-levits` (`chat.kmno.cloud`). Este projeto ainda não tem VPS definida.
- **Omie: incluir/alterar/faturar/gerar Pix são reais e imediatos.** Teste em leitura primeiro. Nunca gere cobrança ou pedido de teste em produção sem o Lucas autorizar.
- **Nunca commite segredo** (app_key/secret da Omie, chave Supabase service_role, token Z-API). Use `.env` (já no `.gitignore`) e mantenha o `.env.example` atualizado só com os nomes das variáveis.
- **Faça backup antes de push** que reescreva algo importante.

## Integrações previstas

| Sistema | Uso | Observação |
|---|---|---|
| Omie | itens, fotos, preços/descontos, clientes, vendedores, pedidos, Pix | Mesma app_key/secret da KMNO usada nas outras automações (confirmar qual empresa com o Lucas) |
| Supabase | banco do catálogo, carrinho, usuários, cache da Omie | Projeto ainda não definido (próprio ou "KMNO CRM") |
| Z-API | mandar resumo do pedido no WhatsApp | Já contratado |
| Frete Barato | frete | Já em uso; aviso de frete ao cliente ainda não existe |

## Projetos relacionados (contexto, não mexer sem pedir)

- **Chat Levits** (`edgarlevits/chat-levits`, branch `proto/letalk`): CRM de WhatsApp/Instagram da KMNO. Já sincroniza produtos/tabelas de preço da Omie no Supabase "KMNO CRM" (`omie_produtos`, `omie_tabelas_preco`, `omie_tabela_preco_itens`) — pode ser reaproveitado se a decisão for usar a infra dele.
- **kmno-cadastro-itens**: cadastro automático de itens na Omie.
