# Fluxograma — Módulo `catalogo`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (linhas indicadas). Em `fonte/index.html`, subtraia 10 das linhas do código.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Construção do catálogo a partir de `MENU_DATA` e renderização da árvore **Categoria → Grupo → Item → Variante**, incluindo formatação de dinheiro e exibição de preços.

## Fluxo principal

```mermaid
flowchart TD
    A["MENU_DATA (array literal, L627-L2526)"] --> B["new Category(data) (L476-L489)"]
    A --> C["new MenuGroup(g, category.title) (L465-L474)"]
    A --> D["new MenuItem(item, context) (L433-L463)"]
    D --> E["new Variant(v) (L423-L429)"]
    B --> F["new MenuCatalog(categories) (L492-L518)"]
    F --> G["itemsById: Map(id → MenuItem)"]
    F --> H["renderChips() → MenuView.chipsHtml() (L2684, L2550)"]
    H --> I["Chips: Tudo (total) + categoria (itemCount)"]
    F --> J["catalog.filter(categoryId, query) (L503-L517)"]
    J --> K["MenuView.menuHtml(result) (L2601)"]
    K --> L["categoryHtml → groupHtml → itemHtml (L2589, L2577, L2566)"]
    L --> M{"item.hasVariants?"}
    M -->|não| N["Money.format(item.priceCents)"]
    M -->|sim| O["spans com variant.label + Money.format(variant.priceCents)"]
    L --> P{"item.photo?"}
    P -->|sim| Q["img thumb + alt + object-position:photo.pos"]
    P -->|não| R["sem thumbnail (classe item)"]
```

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| `MENU_DATA` é a fonte única dos itens; cada `Category` instancia grupos e cada grupo instancia itens e variantes. | `index.html` L627–L2526, L476–L489, L465–L474, L433–L444 | 🟢 |
| `Money.format(cents)` divide por 100, fixa 2 casas, troca `.` por `,` e insere ponto nos milhares. Ex.: `14000` → `R$ 140,00`. | L413–L419 | 🟢 |
| Item com variantes usa `priceCents: null`; item sem variantes usa `priceCents` numérico. | L453–L456; dados (22 itens com variantes, 102 sem) | 🟢 |
| `MenuItem.unitPriceCents(variant, withGin)` usa o preço da variante quando há variante, senão o preço do item, e soma `CONFIG.ginExtraCents` se `withGin`. | L453–L456 | 🟢 |
| `MenuItem.orderName` = `orderPrefix` + nome. O prefixo vem do item, se definido; senão, do grupo. Ex.: `Pastel Misto Presunto e Queijo` (override no item) vs. `Pastel de Frango` (prefixo do grupo). | L441, L447 | 🟢 |
| `MenuItem.metaLabel` mostra `categoria · grupo` quando o grupo tem nome diferente do título da categoria. | L448–L452 | 🟢 |
| `MenuCatalog` monta `itemsById` na construção; `findItem(id)` devolve o item ou `null`. | L492–L501 | 🟢 |
| `MenuCatalog.filter` devolve apenas categorias e grupos com itens visíveis, além de `visibleTotal` e `query` normalizada. | L503–L517 | 🟢 |
| `Category.itemCount` soma os itens dos grupos; `MenuCatalog.totalItems` soma as categorias. | L488, L500 | 🟢 |
| Não há validação em runtime dos dados (preço negativo, id duplicado etc.); os 124 ids são únicos na amostra. | L433–L444; dados | 🟢 |
| Categorias usam `img` (string) + `alt`; itens usam `photo` (`src`, `alt`, `pos`); grupos usam `banner` (`src`, `alt`, sem `pos`). | L482–L483, L438, L469, L2581–L2582 | 🟢 |
| Escapamento: nomes, descrições, labels, alt e preços passam por `escapeHtml`; URLs de imagem de categoria (`category.img`) e de banner são inseridas diretamente em `src` (vêm dos dados). | L2535–L2538, L2560–L2575, L2579–L2594 | 🟢 |

## Dados observados 🟢

- 6 categorias · 13 grupos · **124 itens** · 44 variantes · 124 fotos · 1 banner de grupo.
- 22 itens têm variantes (preço no item é `null`); 102 itens têm preço próprio.
- 9 variantes permitem gin, em 9 itens — todos do módulo `drinks`.
- 30 itens recebem `orderPrefix` de grupo (Sucos 10, Caldinho 6, Pastéis 7, Porções 7); 1 item sobrescreve o prefixo.
- 23 itens têm descrição preenchida; 101 têm descrição vazia.
- Faixa de preços: **R$ 4,00** (400 centavos) a **R$ 160,00** (16000 centavos).
- Ids seguem o padrão `categoria-grupo-nome` (ex.: `sucos-sucos-de-polpa-acerola`).

## Funções e métodos

| Função/método | Local | Parâmetros | Retorno |
|---|---|---|---|
| `Money.format(cents)` | L413 | `cents: number` | `string` formatada em pt-BR |
| `MenuItem.unitPriceCents(variant, withGin)` | L453 | `variant: Variant\|null`, `withGin: boolean` | centavos |
| `MenuItem.matches(normalizedQuery)` | L457 | `normalizedQuery: string` | `boolean` |
| `Category.itemCount` | L488 | — | número de itens |
| `MenuCatalog.totalItems` | L500 | — | total de itens |
| `MenuCatalog.findItem(id)` | L501 | `id: string` | `MenuItem\|null` |
| `MenuCatalog.filter(categoryId, rawQuery)` | L503 | `categoryId: string`, `rawQuery: string` | `{ visible, visibleTotal, query }` |
| `MenuView.priceHtml(item)` | L2560 | `item: MenuItem` | HTML de preço(s) |
| `MenuView.itemHtml(item, query)` | L2566 | `item: MenuItem`, `query: string` | HTML de um item |
| `MenuView.groupHtml(group, items, query)` | L2577 | `group`, `items[]`, `query` | HTML do grupo |
| `MenuView.categoryHtml(category, groups, query)` | L2589 | `category`, `groups[]`, `query` | HTML da seção |
| `MenuView.menuHtml(filterResult)` | L2601 | resultado do filtro | HTML de todas as seções |
