# Catálogo, Design Técnico

> Unit `catalogo` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `data-dictionary.md`, `code-analysis.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `CONFIG` | objeto congelado `{whatsappUrl, ginExtraCents, maxQuantity}` | — | Constantes de negócio | 🟢 L406 |
| `Money.format` | `(cents: number)` | `string` | pt-BR, ex.: `R$ 140,00` | 🟢 L413 |
| `Variant` | `new Variant({label, priceCents, allowsGin = false})` | instância | `allowsGin` default `false` | 🟢 L423 |
| `MenuItem` | `new MenuItem(data, context)` | instância | `context = {categoryTitle, groupName, orderPrefix}` | 🟢 L433 |
| `MenuItem.unitPriceCents` | `(variant: Variant\|null, withGin: boolean)` | `number` (centavos) | Não valida `allowsGin` | 🟢 L453 |
| `MenuItem.matches` | `(normalizedQuery: string)` | `boolean` | Busca em nome/descrição/grupo/categoria | 🟢 L457 |
| `MenuItem.hasVariants` | getter | `boolean` | `variants.length > 0` | 🟢 L445 |
| `MenuItem.offersGin` | getter | `boolean` | Alguma variante com `allowsGin` | 🟢 L446 |
| `MenuItem.orderName` | getter | `string` | `orderPrefix + name` | 🟢 L447 |
| `MenuItem.metaLabel` | getter | `string` | `categoria` ou `categoria · grupo` | 🟢 L448 |
| `MenuGroup` | `new MenuGroup(data, categoryTitle)` | instância | Constrói itens com contexto | 🟢 L465 |
| `Category` | `new Category(data)` | instância | Constrói grupos com seu `title` | 🟢 L476 |
| `Category.itemCount` | getter | `number` | Soma de itens dos grupos | 🟢 L488 |
| `MenuCatalog` | `new MenuCatalog(categories)` | instância | Monta `itemsById` | 🟢 L492 |
| `MenuCatalog.totalItems` | getter | `number` | Soma de `itemCount` | 🟢 L500 |
| `MenuCatalog.findItem` | `(id: string)` | `MenuItem\|null` | `undefined` vira `null` | 🟢 L501 |
| `MenuCatalog.filter` | `(categoryId: string, rawQuery: string)` | `{visible, visibleTotal, query}` | Detalhado na unit `busca-filtros` | 🟢 L503 |
| `MenuView.chipsHtml` | `(categories: Category[], totalItems: number)` | `string` (HTML) | Chips "Tudo" + categorias | 🟢 L2550 |
| `MenuView.priceHtml` | `(item: MenuItem)` | `string` (HTML) | Preço próprio ou blocos de variantes | 🟢 L2560 |
| `MenuView.itemHtml` | `(item: MenuItem, query: string)` | `string` (HTML) | Botão `.item` com thumb, nome, descrição, preço | 🟢 L2566 |
| `MenuView.groupHtml` | `(group: MenuGroup, items: MenuItem[], query: string)` | `string` (HTML) | Nome, banner, nota, itens | 🟢 L2577 |
| `MenuView.categoryHtml` | `(category: Category, groups: object[], query: string)` | `string` (HTML) | Cabeçalho de categoria + grupos + nota | 🟢 L2589 |
| `MenuView.menuHtml` | `(filterResult: object)` | `string` (HTML) | Concatena categorias visíveis | 🟢 L2601 |

## Fluxo Principal

1. 🟢 Na carga do `<script>`, o array literal `MENU_DATA` (L627–L2526) é lido (L2528: `new MenuCatalog(MENU_DATA.map(data => new Category(data)))`).
2. 🟢 `Category(data)` cria os campos da categoria e mapeia `groups` para `MenuGroup(g, this.title)` (L476–L489).
3. 🟢 `MenuGroup(g, categoryTitle)` guarda nome/nota/banner e mapeia cada item para `MenuItem(item, {categoryTitle, groupName: name, orderPrefix})` (L465–L474).
4. 🟢 `MenuItem` guarda `id`, `name`, `description`, `photo`, `priceCents`, `variants` (`Variant[]`), `orderPrefix` e contexto; `Variant` guarda label/preço/gin (L423–L463).
5. 🟢 `MenuCatalog` percorre categorias/grupos/itens e monta `itemsById` (Map) (L492–L499).
6. 🟢 O controller chama `renderChips()` e `renderMenu()` (L2940–L2943); as views transformam os dados em HTML (`MenuView`).
7. 🟢 Para exibir preço, `MenuView.priceHtml` escolhe entre `Money.format(item.priceCents)` (sem variantes) ou um bloco por variante com `<small>label</small>` + preço (L2560–L2565).

## Fluxos Alternativos

- 🟢 **Item com variantes:** `hasVariants` verdadeiro; `priceCents` é `null`; a lista/detalhe mostra os preços por variante.
- 🟢 **Item sem variantes:** usa `priceCents` próprio.
- 🟢 **Item sem foto:** `itemHtml` omite o thumbnail; o detalhe usa fallback (unidade `detalhe-item`); a sacolinha usa a inicial do nome.
- 🟢 **Item sem descrição:** `itemHtml` omite o `<span class="desc">`; o detalhe esconde o parágrafo.
- 🟢 **Grupo sem nome:** `groupHtml` omite o `<h3>`; grupos "Almoço" e "Petiscos" se comportam assim.
- 🟢 **Grupo com banner:** renderiza `<img>` de 170px de altura (banner do grupo Pastéis).
- 🟢 **Categoria com nota:** renderiza bloco `.note` com ícone (Almoço e Drinks).
- 🟢 **`findItem` com id inexistente:** retorna `null` (usado por `openDetail`, que então retorna sem abrir).
- 🟢 **Dados inválidos (Q13):** na reimplementação, a validação em build/teste rejeita ids duplicados, preços ausentes/negativos, variantes incompletas e fotos inexistentes; o legado não valida.

## Dependências

- 🟢 `CONFIG` (L406–L410) para `ginExtraCents` (preço unitário) e `maxQuantity` (limite, via outras units).
- 🟢 `Text.normalize` (L618–L623) para `MenuItem.matches`.
- 🟢 `MenuView` e `escapeHtml`/`highlightHtml` (L2535–L2606) para renderizar o catálogo; `highlightHtml` pertence à busca.
- 🟢 `MENU_DATA` (dados literais) e, na raiz, imagens em data URI; no fonte, `assets/`.
- 🟡 Consumido por `busca-filtros` (filtro/contagem), `detalhe-item` (item/variante/preço), `sacolinha` (snapshot de item) e `pedido-whatsapp` (nome/preço).

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Preços em centavos inteiros; formatação na borda de exibição | `Money.format` L413; `unitPriceCents` L453 | 🟢 |
| Preço do item ou variantes (mutuamente exclusivos na prática) | L438–L440; dados com `priceCents: null` em 22 itens | 🟢 |
| Id estável por item, usado em clique/foto/mesclagem | `data-item-id` L2569; `key` L533–L535 | 🟢 |
| Prefixo de pedido hierárquico (grupo, com override de item) | L441, L471 | 🟢 |
| Views estáticas puras recebem dados e devolvem HTML; controller escreve no DOM | L2531–L2606; L2653–L2944 | 🟢 |
| Catálogo sem banco: `MENU_DATA` literal | L627–L2526 | 🟢 |
| Sem validação em runtime | L433–L444 | 🟢 |
| Imagens embutidas (raiz) vs. referenciadas (fonte) | raiz com 134 `data:image/`; fonte com 133 refs a `assets/` | 🟢 |

## Estado Interno

- 🟢 `catalog`: instância única de `MenuCatalog` criada no bootstrap (L2528). Contém `categories` (estrutura imutável na prática) e `itemsById` (Map). Não há mutação de itens após a criação.
- 🟢 Não há estado persistido de catálogo; toda carga reexecuta a construção a partir de `MENU_DATA`.
- 🟢 Contagens (`itemCount`, `totalItems`) são derivadas em tempo de chamada.
- 🟡 Se um item fosse alterado em memória, o snapshot já adicionado à sacolinha não seria atualizado (unidade `sacolinha`).

## Observabilidade

- 🟢 Nenhum log, métrica, trace ou telemetria no código; nenhuma instrumentação.
- 🟢 Não há mensagens de erro de carga/validação; falhas de dados não são reportadas.

## Riscos e Lacunas

- 🟢 **Q1:** o processo atual é externo (assistido por IA/Muse) e não versionado; na reimplementação, criar script reproduzível a partir da fonte.
- 🟢 **Q2:** fonte autoritativa = transcrição do cardápio físico (2026-12-12); atualização manual pelo desenvolvedor; preços ainda aguardam conferência item a item.
- 🟢 **Q13:** validação em build/teste e ids explícitos de grupos/variantes são requisitos da reimplementação.
- 🟡 README descreve imagens em `assets/` enquanto o artefato publicado as embute (BR-44): instrução pode induzir erro de manutenção.
- 🟢 IDs duplicados não ocorrem nos dados atuais (124/124 únicos).
- 🟡 A busca sobre o título da categoria faz termos como "pastel" alcançarem todos os itens da categoria `caldinho` (comportamento confirmado, mas possivelmente inesperado).
