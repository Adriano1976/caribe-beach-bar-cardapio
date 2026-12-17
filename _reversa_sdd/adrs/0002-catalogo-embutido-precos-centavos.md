# ADR 0002 — Catálogo embutido no JavaScript, com preços em centavos e ids estáveis

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commit `4062d0d`)
- **Decidido por:** Adriano Santos
- **Confiança:** 🟢 CONFIRMADO

## Contexto

O cardápio tem 124 itens em 6 categorias, cada um com foto, descrição opcional, preço ou variantes (ex.: Copo/Jarra), além de notas e destaques. Sem banco de dados (ADR 0001), os dados precisavam viver dentro do próprio artefato, mas com preço confiável para cálculo de pedido e sem acumular erros de ponto flutuante. O `README.md` registra explicitamente que o preço é "sempre em centavos" e que o id do item é estável.

## Decisão

Armazenar o cardápio como um **array JavaScript literal** `MENU_DATA`, com **preços em centavos inteiros**, **ids estáveis** por item (`categoria-grupo-nome`), **preço do item ou lista de variantes** (`priceCents: null` quando há variantes), foto e prefixo de pedido dentro de cada item/grupo. Formatar dinheiro apenas na exibição, com `Money.format`.

## Evidências

- `const MENU_DATA = [...]` em `index.html` L627–L2526 (124 itens, 44 variantes).
- `class Money` com `format(cents)` (L413–L419), usado em preços, subtotais, totais e mensagem.
- `MenuItem` guarda `id`, `photo`, `priceCents` e `variants` (L433–L444); `Variant` guarda `label`, `priceCents` e `allowsGin` (L423–L429).
- `README.md`: "preço em centavos (número), foto dentro do item, id estável por item".
- Commit `4062d0d` ("Cardápio online ... 124 itens com foto, detalhe, sacolinha e pedido pelo WhatsApp") já trazia o array.

## Consequências

- 🟢 O catálogo é versionado junto com o código; cada preço ou item novo é uma alteração de arquivo e uma publicação.
- 🟢 Cálculos de pedido são feitos em inteiros (centavos) e formatados em um único lugar; sem banco/API, não há inconsistência entre servidor e tela.
- 🟢 Ids estáveis sustentam clique, foto e mesclagem de linhas da sacolinha.
- 🟡 O conteúdo não é editável por pessoa não técnica sem editar HTML; não há CMS, planilha ou painel.
- 🟡 Não há validação em runtime de ids duplicados, preços negativos ou estrutura; erros de edição só aparecem em execução.
- 🟢 **Q2:** a fonte autoritativa é a transcrição do cardápio físico (2026-12-12), materializada em `MENU_DATA`; atualização manual pelo desenvolvedor; preços a conferir item a item.
- 🟡 Linhas da sacolinha guardam o preço/nome do momento da inclusão; alteração do catálogo na mesma sessão não recalcula linhas já adicionadas.
