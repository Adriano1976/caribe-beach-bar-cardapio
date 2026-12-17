# Fluxograma — Módulo `sacolinha`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código).
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Sacolinha de pedido em memória: adição e mesclagem de linhas, alteração de quantidade, remoção, limpeza, total, contagem, FAB, estado vazio e persistência de observação geral.

## Fluxo principal

```mermaid
flowchart TD
    A["addSelectionToCart() (L2841)"] --> B["cart.add({item, variant, withGin, observation, quantity}) (L551)"]
    B --> C["new CartLine({id: nextLineId, ...selection}) (L521)"]
    C --> D["key = [itemId, variantLabel, withGin? 'gin':'', observation].join('|')"]
    D --> E{"Já existe linha com a mesma key?"}
    E -->|sim| F["existing.quantity = min(99, existing.quantity + candidate.quantity)"]
    E -->|não| G["nextLineId++; lines.push(candidate)"]
    F --> H["renderCart(); refreshCartFab(); showToast(...)"]
    G --> H
    H --> I["FAB visível: 'Ver pedido · N item(ns) · R$ total'"]
    I --> J["Clique no FAB → openCart() → renderCart() → openOverlay(#cart)"]
    J --> K["Ações na linha (delegação em #cartLines)"]
    K --> L["plus/minus → cart.changeQuantity(id, ±1) (L563)"]
    K --> M["remove → cart.remove(id) (L569)"]
    L --> N{"quantity <= 0?"}
    N -->|sim| M
    N -->|não| O["renderCart(); refreshCartFab(); restaura foco"]
    M --> O
    O --> P["Linha com quantidade > 99 é limitada a 99"]
    P --> Q["Clique em Limpar → cart.clear(); cartObs=''; renderCart()"]
    Q --> R["Fecha com Voltar → closeCart() → FAB recebe foco (se visível)"]
```

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| Cada linha guarda `id`, `itemId`, `name` (= `item.orderName`), `variantLabel`, `withGin`, `observation`, `unitCents`, `quantity` e `photo`. | L521–L532 | 🟢 |
| A chave de mesclagem é `itemId|variantLabel|gin|observation`; mesma chave soma quantidades, chaves diferentes criam linhas novas. | L533–L535, L551–L560 | 🟢 |
| O id da linha (`nextLineId`) começa em 1 e só é incrementado quando uma linha nova é criada; `clear()` não reinicia o contador. | L547, L558, L570 | 🟢 |
| A quantidade de cada linha é limitada a `CONFIG.maxQuantity = 99`; `changeQuantity` remove a linha quando a quantidade chega a ≤ 0. | L563–L568, L409 | 🟢 |
| `Cart.count` soma as **quantidades** (não o número de linhas); `Cart.totalCents` soma os subtotais; `Cart.isEmpty` olha `lines.length`. | L548–L550 | 🟢 |
| `CartLine.subtotalCents = unitCents × quantity`; `extrasLabel` lista variante (se houver) e "com gin" (se marcado). | L536–L542 | 🟢 |
| O FAB fica oculto quando a sacolinha está vazia; visível, mostra contagem e total e tem `aria-label` igual à label. | L2799–L2805 | 🟢 |
| `renderCart` oculta o estado vazio, o resumo, a barra de pedido e o botão Limpar conforme a sacolinha esteja vazia; atualiza as linhas e o link do pedido. | L2811–L2818 | 🟢 |
| A sacolinha é só em memória: não há `localStorage`, `sessionStorage` ou envio; recarregar a página esvazia o pedido. | L546–L571; ausência de storage | 🟢 |
| Limpar esvazia `cart.lines` e o campo de observação geral, mas não toca no `nextLineId`. | L570, L2907–L2913 | 🟢 |
| A observação geral fica no `<textarea id="cartObs">` (fora do modelo) e é usada apenas ao montar o link do WhatsApp. | L374–L377, L2809 | 🟢 |
| O foco, após uma ação em linha, tenta ficar no mesmo botão de ação; se ele não existir mais, vai para o botão "−" ou para o botão Voltar. | L2863–L2867 | 🟢 |
| A linha guarda uma cópia do `unitCents`, nome e foto no momento da inclusão; não há recálculo por linha quando o estado global muda (os dados do menu são estáticos na página). | L524–L532 | 🟢 |
| Chave com separador `|` pode, em tese, colidir se uma observação contiver segmentos que imitem variante/gin; os labels atuais não contêm `|`. | L534 | 🟡 (risco teórico) |

## Funções e métodos

| Função/método | Local | Parâmetros | Retorno |
|---|---|---|---|
| `Cart.add(selection)` | L551 | `selection: {item, variant, withGin, observation, quantity}` | `CartLine` (nova ou mesclada) |
| `Cart.findLine(id)` | L562 | `id: number` | `CartLine\|null` |
| `Cart.changeQuantity(id, delta)` | L563 | `id: number`, `delta: number` | — |
| `Cart.remove(id)` | L569 | `id: number` | — |
| `Cart.clear()` | L570 | — | — |
| `CartView.lineHtml(line)` | L2620 | `line: CartLine` | HTML da linha |
| `CartView.linesHtml(cart)` | L2645 | `cart: Cart` | HTML das linhas |
| `CartView.fabLabel(cart)` | L2646 | `cart: Cart` | `"Ver pedido · N item(ns) · R$ total"` |
| `refreshCartFab()` | L2799 | — | — |
| `renderCart()` | L2811 | — | — |
| `openCart()` | L2819 | — | — |
| `closeCart()` | L2823 | — | — |
| `handleCartAction(action, lineId)` | L2856 | `action: "plus"\|"minus"\|"remove"`, `lineId: number` | — |
| `showToast(message)` | L2829 | `message: string` | — |
