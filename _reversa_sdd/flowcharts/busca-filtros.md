# Fluxograma — Módulo `busca-filtros`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código).
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Busca textual sem acento, filtro por categoria (chips), contagem de resultados, estado vazio e destaque do termo encontrado.

## Fluxo principal

```mermaid
flowchart TD
    A["Bootstrap: renderChips(); renderMenu() (L2940-L2943)"] --> B["renderChips() → MenuView.chipsHtml(categories, totalItems)"]
    A --> C["renderMenu() (L2692)"]
    C --> D["catalog.filter(uiState.categoryId, uiState.query)"]
    D --> E["Text.normalize(query.trim())"]
    E --> F{"Para cada categoria:\n categoryId === 'todos' ou igual ao id?"}
    F -->|não| G["ignora categoria"]
    F -->|sim| H["Para cada grupo: filtrar itens por item.matches(query)"]
    H --> I{"Grupo tem itens visíveis?"}
    I -->|não| J["ignora grupo"]
    I -->|sim| K["inclui grupo; soma visibleTotal"]
    K --> L["MenuView.menuHtml(result) → innerHTML"]
    L --> M{"visibleTotal === 0?"}
    M -->|sim| N["mostra #empty (classe show)"]
    M -->|não| O["oculta #empty"]
    L --> P{"result.query não vazio?"}
    P -->|sim| Q["mostra contagem 'N item(ns) encontrado(s) para “query”'"]
    P -->|não| R["oculta contagem"]
    L --> S{"uiState.query truthy?"}
    S -->|sim| T["mostra botão limpar (classe show)"]
    S -->|não| U["oculta botão limpar"]
```

```mermaid
flowchart LR
    A1["Clique em chip (.chip)"] --> A2["selectCategory(data-cat) (L2706)"]
    A2 --> A3["uiState.categoryId = id; markActiveChip(); renderMenu()"]
    A3 --> A4{"id !== 'todos'?"}
    A4 -->|sim| A5["scrollIntoView({behavior:'smooth', block:'start'}) em #sec-id"]
    A4 -->|não| A6["permanece no topo"]
    B1["Digite em #q (input)"] --> B2["uiState.query = value; renderMenu()"]
    C1["Clique em #clearQ"] --> C2["q.value=''; uiState.query=''; renderMenu(); q.focus()"]
    D1["Clique em #resetAll"] --> D2["resetMenu() (L2715): limpa busca e volta para 'todos'"]
```

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| `Text.normalize(s)` aplica `toLowerCase()` + `normalize("NFD")` + remoção de diacríticos (`\u0300-\u036f`). | L619–L621 | 🟢 |
| A busca é substring sobre `nome + descrição + nome do grupo + título da categoria`, já normalizada. | L457–L462 | 🟢 |
| A busca **não** considera id, label de variante, tag ou subtítulo da categoria. Ex.: procurar "jarra" não encontra itens cujas variantes incluem "Jarra". | L457–L462 | 🟢 |
| O filtro por categoria aceita `"todos"` ou o `id` exato; o filtro textual é aplicado antes de decidir se grupo/categoria aparecem. | L503–L515 | 🟢 |
| Grupos e categorias sem itens visíveis desaparecem do HTML. | L503–L515, L2577–L2605 | 🟢 |
| A contagem de resultados usa `visibleTotal`; singular para 1, plural caso contrário; a mensagem usa o texto original digitado (`trim()`), entre aspas curvas. | L2696–L2700 | 🟢 |
| `highlightHtml` normaliza o texto para localizar a primeira ocorrência do termo normalizado e marca apenas essa ocorrência com `<mark>`. | L2540–L2547 | 🟢 |
| O termo buscado é destacado no nome e na descrição de cada item. | L2572–L2573 | 🟢 |
| O estado vazio aparece quando `visibleTotal === 0`; o botão "Ver cardápio completo" (`#resetAll`, listener L2883) chama `resetMenu`. | L285–L289, L2883, L2715–L2721 | 🟢 |
| Chips mostram contagem total por categoria (`Category.itemCount`), **não** a contagem filtrada; a contagem não muda durante a busca. | L2550–L2558, L2684–L2686 | 🟢 |
| Selecionar categoria não limpa a busca; categoria + busca são cumulativas. | L2692–L2693, L2706–L2709 | 🟢 |
| Se a busca contiver apenas espaços, `result.query` é vazio (sem contagem, sem filtro), mas `uiState.query` é truthy e o botão de limpar aparece. | L504, L2692–L2704 | 🟢 |
| "todos" é a categoria inicial e o estado de retorno de `resetMenu`. | L2668, L2718 | 🟢 |
| A rolagem para a categoria usa `scrollMarginTop` definido no CSS (170px / 150px em telas ≥760px). | L80, L249, L2710–L2713 | 🟢 |
| O filtro usa `Text.normalize(rawQuery.trim())`; o campo `query` do retorno é normalizado. | L503–L505 | 🟢 |

## Comportamentos derivados (exemplos)

- 🟢 Buscar `"camarao"` encontra itens com "Camarão" em nome/descrição (ex.: `Caldinho de Camarão`, `Moqueca de Camarão (400g)`, `Camarão Alho e Óleo 400g`).
- 🟢 Buscar `"pastel"` tende a trazer todos os itens da categoria `Caldinho, Pastéis & Porções`, porque o título da categoria entra no texto de busca.
- 🟢 Buscar `"jarra"` não traz os sucos, pois "Jarra" é label de variante e não faz parte do texto indexado.
- 🟢 Buscar `"suco"` traz itens de `Sucos` (grupo "Sucos de polpa"/"Sucos de fruta" aparece no texto) e pode trazer outros itens com "suco" no nome/descrição.

## Funções e métodos

| Função/método | Local | Parâmetros | Retorno |
|---|---|---|---|
| `Text.normalize(s)` | L619 | `s: string` | `string` normalizada |
| `MenuItem.matches(normalizedQuery)` | L457 | `normalizedQuery: string` | `boolean` |
| `MenuCatalog.filter(categoryId, rawQuery)` | L503 | `categoryId: string`, `rawQuery: string` | `{visible, visibleTotal, query}` |
| `escapeHtml(s)` | L2535 | `s: any` | `string` escapada |
| `highlightHtml(text, normalizedQuery)` | L2540 | `text: string`, `normalizedQuery: string` | HTML com `<mark>` |
| `MenuView.chipsHtml(categories, totalItems)` | L2550 | `categories: Category[]`, `totalItems: number` | HTML dos chips |
| `renderChips()` | L2684 | — | reescreve `#chips` e aplica listeners |
| `markActiveChip()` | L2687 | — | atualiza `aria-pressed` |
| `renderMenu()` | L2692 | — | atualiza `#menu`, `#empty`, `#resultCount`, `#clearQ` |
| `selectCategory(categoryId)` | L2706 | `categoryId: string` | atualiza estado, renderiza e rola |
| `resetMenu()` | L2715 | — | limpa busca e categoria, renderiza |
