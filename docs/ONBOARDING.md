# Onboarding — kmno-catalogo

Guia pra quem vai começar a trabalhar neste projeto.

## 1. Em uma frase

Um "mini iFood" pra cliente PJ: ele entra pelo celular, vê os produtos com foto, põe no carrinho com o "+", fecha o pedido e recebe o resumo no WhatsApp, com Pix pra pagar. Começa só com a **Aliance**, cliente de academias.

## 2. Leia nesta ordem

1. `README.md` — o desenho do sistema.
2. `DIARIO.md` — o que já foi decidido, por data.
3. `PENDENCIAS.md` — o que está em aberto e as primeiras tarefas.
4. `docs/MAPEAMENTO-OMIE.md` — de onde vêm os dados.
5. `CLAUDE.md` — regras de trabalho (valem pra você também, não só pro Claude).

## 3. Como trabalhamos

- O **Lucas** é o responsável e valida tudo. Na dúvida, pergunte a ele antes de fazer.
- Diga o que vai fazer antes de fazer.
- Não invente regra de negócio: se não está escrito aqui nem foi dito pelo Lucas, pergunte.
- **Omie e Supabase são produção.** Consultar pode; incluir, alterar, gerar pedido ou Pix, só com autorização.
- Nunca coloque senha, chave ou token no repositório. Use o `.env` (copie de `.env.example`); os valores o Lucas passa.
- Terminou algo relevante? Registre no topo do `DIARIO.md` e atualize o `PENDENCIAS.md` no mesmo commit.

## 4. Git

```powershell
git pull                      # sempre antes de começar
git status                    # confira o que mudou
git add <arquivos>
git commit -m "o que mudou"
git push
```

Trabalhe em branch própria quando o código começar (ex.: `git checkout -b feat/catalogo`) e peça revisão ao Lucas antes de juntar na `main`.

## 5. Primeiras tarefas

Estão em `PENDENCIAS.md`, seção **Tarefas de levantamento**. São todas de leitura e ajudam a destravar o desenvolvimento.

## 6. Glossário

- **Omie**: ERP onde ficam produtos, clientes, pedidos e financeiro.
- **Supabase**: banco de dados (Postgres) dos nossos sistemas.
- **Z-API**: serviço que manda mensagem no WhatsApp.
- **Frete Barato**: serviço de cotação/emissão de frete.
- **Chat Levits**: CRM de WhatsApp/Instagram da KMNO, projeto irmão deste.
- **KMNO / Novah / RT**: empresas clientes (Novah é a antiga Blue Line).
- **PJ**: cliente empresa (como a Aliance), atendido pela equipe Externo-PJ da KMNO.
