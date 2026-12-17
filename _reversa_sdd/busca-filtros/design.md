# Busca e Filtros, Design Técnico

> Unit `busca-filtros` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `modules.json`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `Text.normalize` | `(s: string)` | `string` | `toLowerCase` + NFD + remove `\u0300-\u036f` | 🟢 L619 |
| `MenuItem.matches` | `(normalizedQuery: string)` | `boolean` | Legado: nome+descrição+grupo+categoria; Q10: incluir labels de variante (e grupo); id não indexado | 🟢 L457 |
| `MenuCatalog.filter` | `(categoryId: string, rawQuery: string)` | `{visible, visibleTotal, query}` | `visible` = categorias com grupos/itens visíveis | 🟢 L503 |
| `escapeHtml` | `(s: any)` | `string` | Escapa `& < > " '` | 🟢 L2535 |
| `highlightHtml` | `(text: string, normalizedQuery: string)` | `string` | Escapa e marca a primeira ocorrência | 🟢 L2540 |
| `MenuView.chipsHtml` | `(categories: Category[], totalItems: number)` | `string` | Chip "Tudo" + categorias | 🟢 L2550 |
| `renderChips` | `()` | `void` | Reescreve `#chips` | 🟢 L2684 |
| `markActiveChip` | `()` | `void` | Atualiza `aria-pressed` | 🟢 L2687 |
| `renderMenu` | `()` | `void` | Atualiza `#menu`, `#empty`, `#resultCount`, `#clearQ` | 🟢 L2692 |
| `selectCategory` | `(categoryId: string)` | `void` | Estado + render + rolagem | 🟢 L2706 |
| `resetMenu` | `()` | `void` | Limpa busca e categoria | 🟢 L2715 |

## Fluxo Principal

1. 🟢 No bootstrap, `renderChips()` e `renderMenu()` executam após `applyWhatsappLinks()` (L2940–L2943).
2. 🟢 `renderChips()` injeta o HTML de `MenuView.chipsHtml(catalog.categories, catalog.totalItems)` em `#chips` (L2684–L2686); cada chip tem `data-cat` e `aria-pressed` inicial (`todos` = true, categorias = false) (L2550–L2558).
3. 🟢 O evento `click` em `#chips` (delegação) identifica `.chip` e chama `selectCategory(data-cat)` (L2871–L2874).
4. 🟢 O evento `input` em `#q` atualiza `uiState.query` e chama `renderMenu()` (L2879).
5. 🟢 `renderMenu()` chama `catalog.filter(uiState.categoryId, uiState.query)` (L2692–L2693).
6. 🟢 `filter` normaliza a query (`Text.normalize(rawQuery.trim())`), percorre categorias, filtra grupos/itens, ignora categorias/grupos vazios e retorna `visible`, `visibleTotal` e `query` (L503–L517).
7. 🟢 `MenuView.menuHtml(result)` renderiza as seções; os itens usam `MenuView.itemHtml` com `highlightHtml` (L2566–L2575, L2601–L2605).
8. 🟢 `renderMenu` alterna `#empty` (classe `show`) quando `visibleTotal === 0`, mostra a contagem quando `result.query` não é vazia e mostra o botão de limpar conforme `uiState.query` (L2692–L2705).

## Fluxos Alternativos

- 🟢 **Clique em categoria:** `selectCategory` seta `uiState.categoryId`, atualiza `aria-pressed` e re-renderiza; se o id ≠ `"todos"`, rola até `#sec-<id>` com `behavior: "smooth"` (L2706–L2714).
- 🟢 **Limpar busca:** `#clearQ` zera `#q` e `uiState.query`, re-renderiza e foca `#q` (L2880–L2882).
- 🟢 **Reset completo:** `#resetAll` chama `resetMenu`, que zera `#q` e `uiState.query`, volta a categoria `"todos"`, atualiza chips e re-renderiza (L2715–L2721, L2883, L285–L289).
- 🟢 **Sem resultados:** `visibleTotal = 0`; `#empty` exibe "Nada por aqui…" e o botão de reset (L285–L289).
- 🟢 **Query só com espaços:** `rawQuery.trim()` vira vazio; `filter` não filtra e `result.query` é vazio; porém `uiState.query` é truthy, então o botão de limpar aparece (L504, L2696–L2704).
- 🟢 **Categoria desconhecida:** `filter` não casa nenhuma categoria e retorna `visible` vazio/`visibleTotal = 0` (L503–L515).
- 🟡 **Erro de destaque:** se a normalização alterar o comprimento em pontos não previstos, o índice do recorte pode não corresponder ao texto original.

## Dependências

- 🟢 Catálogo (`MenuCatalog.filter`, `MenuItem.matches`, `MenuView` e `Catalog`).
- 🟢 `uiState`, DOM (`#q`, `#chips`, `#menu`, `#empty`, `#resultCount`, `#clearQ`, `#resetAll`) e listeners do controller.
- 🟢 `Text.normalize` e `escapeHtml`/`highlightHtml`.
- 🟢 Guia de acessibilidade: `aria-pressed`, `role="status"` e foco no campo após limpar.
- 🟡 Nenhuma dependência externa de rede.

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Normalização sem acento/caixa na query e no texto | `Text.normalize` L619; uso em `matches`/`filter` | 🟢 |
| Busca substring simples, sem tokenização | `haystack.includes(normalizedQuery)` L461 | 🟢 |
| Texto indexado inclui título da categoria (busca ampla) | L457–L462 | 🟢 |
| Filtro retorna `visible` já podado, evitando renderizar seções vazias | L503–L515 | 🟢 |
| Chips refletem totais do catálogo, não do resultado | `chipsHtml` L2550–L2558; `renderChips` L2684 | 🟢 |
| Re-renderização completa do menu a cada input, sem debounce | L2692–L2695, L2879 | 🟢 |
| Destaque apenas da primeira ocorrência | `indexOf` L2542 | 🟢 |
| Categoria `"todos"` como estado sentinela | L2668, L503–L508 | 🟢 |
| Categoria selecionada rola a página (exceto "todos") | L2710–L2713 | 🟢 |

| Incluir labels de variante/grupo na busca (Q10) | Requisito confirmado pelo usuário em 2026-12-17; legado não indexa | 🟢 |

## Estado Interno

- 🟢 `uiState = { categoryId: "todos", query: "" }` (L2668) — único estado persistente durante a sessão; perdido ao recarregar.
- 🟢 O resultado do filtro (`visible`, `visibleTotal`, `query`) é calculado a cada `renderMenu` e não armazenado.
- 🟢 DOM reflexivo: `#q.value` mantém o texto; `aria-pressed` reflete a categoria ativa; classes `show` refletem visibilidade de `#empty`, `#resultCount`, `#clearQ`.
- 🟡 Nenhuma persistência em URL/histórico; a busca não sobrevive a recarregar nem gera link compartilhável.

## Observabilidade

- 🟢 Nenhum log, métrica ou trace; não há registro de buscas sem resultados.
- 🟢 O estado visível é apenas a UI; não há telemetria de uso.

## Riscos e Lacunas

- 🟡 Sem debounce: cada tecla re-renderiza todo o menu; o custo cresce com o catálogo (124 itens hoje).
- 🟢 `innerHTML` exige escape consistente; nomes/descrições passam por `escapeHtml`, mas URLs de imagem não são escapadas (dados controlados).
- 🟡 Destaque sobre string normalizada pode desalinhar em casos raros de caracteres combinantes.
- 🟢 **Q10:** a reimplementação deve indexar labels de variante/grupo; o id continua fora da busca.
- 🟢 Query só com espaços gera estado inconsistente (sem contagem, com botão de limpar).
- 🟡 Sem testes automatizados; o caso de referência do README não cobre busca.
- 🟢 Alterações devem ser feitas no artefato raiz e no fonte (duplicação); não há build (DT-02).
