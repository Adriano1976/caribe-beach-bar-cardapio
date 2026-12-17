# Sacolinha, Design Técnico

> Unit `sacolinha` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `state-machines.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `CartLine.constructor` | `({id, item, variant, withGin, observation, quantity})` | instância | Guarda `itemId`, `name` (`item.orderName`), `variantLabel`, `unitCents`, `photo` | 🟢 L522 |
| `CartLine.key` | getter | `string` | `[itemId, variantLabel, withGin ? "gin" : "", observation].join("\|")` | 🟢 L533 |
| `CartLine.subtotalCents` | getter | `number` | `unitCents × quantity` | 🟢 L536 |
| `CartLine.extrasLabel` | getter | `string[]` | `[variantLabel?, "com gin"?]` | 🟢 L537 |
| `Cart` | `new Cart()` | instância | `lines=[]`, `nextLineId=1` | 🟢 L546 |
| `Cart.add` | `(selection)` | `CartLine` | Mescla pela chave ou cria linha | 🟢 L551 |
| `Cart.findLine` | `(id: number)` | `CartLine\|null` | Busca por id | 🟢 L562 |
| `Cart.changeQuantity` | `(id: number, delta: number)` | `void` | Clamp; remove se ≤ 0 | 🟢 L563 |
| `Cart.remove` | `(id: number)` | `void` | Remove por id | 🟢 L569 |
| `Cart.clear` | `()` | `void` | `lines = []` | 🟢 L570 |
| `Cart.count` | getter | `number` | Soma das quantidades | 🟢 L548 |
| `Cart.totalCents` | getter | `number` | Soma dos subtotais | 🟢 L549 |
| `Cart.isEmpty` | getter | `boolean` | `lines.length === 0` | 🟢 L550 |
| `CartView.lineHtml` | `(line: CartLine)` | `string` (HTML) | Linha com thumb/fallback, nome, extras, obs, controles | 🟢 L2620 |
| `CartView.linesHtml` | `(cart: Cart)` | `string` (HTML) | Concatena linhas | 🟢 L2645 |
| `CartView.fabLabel` | `(cart: Cart)` | `string` | "Ver pedido · N item(ns) · R$ total" | 🟢 L2646 |
| `refreshCartFab` | `()` | `void` | Mostra/oculta e rotula o FAB | 🟢 L2799 |
| `refreshCartOrderLink` | `()` | `void` | Atualiza totais e `href` do botão de pedido | 🟢 L2806 |
| `renderCart` | `()` | `void` | Alterna vazio/resumo/barra/limpar; renderiza linhas; atualiza link | 🟢 L2811 |
| `openCart` / `closeCart` | `()` | `void` | Abre/fecha overlay e restaura foco | 🟢 L2819 / L2823 |
| `handleCartAction` | `(action: "plus"\|"minus"\|"remove", lineId: number)` | `void` | Aplica ação, renderiza, atualiza FAB e foco | 🟢 L2856 |
| `showToast` | `(message: string)` | `void` | Toast temporário de 2600 ms | 🟢 L2829 |

## Fluxo Principal

1. 🟢 `addSelectionToCart` (unit `detalhe-item`) chama `cart.add({item, variant, withGin, observation, quantity})` (L2845–L2851).
2. 🟢 `Cart.add` cria um `CartLine` candidato com `id = nextLineId` (L552) e calcula a chave (L533–L535).
3. 🟢 Se já existe linha com a chave, soma `quantity` limitando a `CONFIG.maxQuantity` (99) e não incrementa `nextLineId`; senão incrementa `nextLineId` e adiciona a linha (L553–L560).
4. 🟢 `addSelectionToCart` fecha o detalhe, chama `refreshCartFab()` e mostra toast (L2852–L2854).
5. 🟢 O FAB (quando visível) é clicado → `openCart()` → `renderCart()` → `openOverlay(#cart, #cartBack)` (L2819–L2822).
6. 🟢 `renderCart` alterna `#cartEmpty`, `#cartSummary`, `#cartOrderbar`, `#cartClear`; injeta `CartView.linesHtml(cart)` em `#cartLines`; chama `refreshCartOrderLink()` (L2811–L2818).
7. 🟢 Cliques em `[data-action]` dentro de `#cartLines` (delegação) chamam `handleCartAction(action, lineId)`; `plus`/`minus` usam `changeQuantity`, `remove` usa `remove` (L2915–L2918, L2856–L2861).
8. 🟢 `handleCartAction` re-renderiza, atualiza FAB e tenta focar o mesmo botão de ação (ou "−"/Voltar) (L2861–L2868).

## Fluxos Alternativos

- 🟢 **Sacolinha vazia:** `#cartEmpty` visível; resumo, barra de pedido e botão limpar ocultos; FAB oculto (L2811–L2818, L2799–L2801).
- 🟢 **Quantidade ≤ 0:** `changeQuantity` remove a linha (L563–L568).
- 🟢 **Mesclagem:** mesma chave soma até 99; `nextLineId` não muda (L553–L557).
- 🟢 **Chave diferente** (item/variante/gin/observação): cria nova linha (L553–L560).
- 🟢 **Limpar:** `cart.clear()`, `cartObs.value = ""`, `renderCart()`, `refreshCartFab()`, foco em `cartBack` (L2907–L2913).
- 🟢 **Observação geral:** evento `input` em `#cartObs` chama apenas `refreshCartOrderLink`, sem re-renderizar linhas (L2914, L2806–L2810).
- 🟢 **Fechar:** `closeCart` devolve foco ao FAB se ainda visível (L2823–L2828).
- 🟢 **Linha sem foto:** `CartView.lineHtml` mostra a inicial do nome em `.thumb-fallback` (L2622–L2624).
- 🟡 **Chave com separador `|`:** observação/variante com `|` poderia colidir com outra chave; labels atuais não contêm `|`.

## Dependências

- 🟢 `catalogo`: `MenuItem` (via linha/selection), `variantLabel`, `unitPriceCents`, `photo`.
- 🟢 `detalhe-item`: recebe a seleção via `addSelectionToCart`.
- 🟢 `pedido-whatsapp`: `refreshCartOrderLink` usa `WhatsAppMessage.orderUrl`; a observação geral é lida de `#cartObs`.
- 🟢 `acessibilidade-navegacao`: `openOverlay`, `closeOverlay`, foco, `showToast`.
- 🟢 `CONFIG.maxQuantity`.
- 🟢 DOM: `#cartFab`, `#cartFabLabel`, `#cart`, `#cartBack`, `#cartClear`, `#cartLines`, `#cartEmpty`, `#cartSummary`, `#cartTotal`, `#cartObs`, `#cartOrderbar`, `#cartOrderBtn`, `#cartOrderTotal`, `#toast`.

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Mesclagem por chave composta item+variante+gin+observação | L533–L535, L551–L560 | 🟢 |
| Estado apenas em memória (sem storage) | L546–L571; ausência de storage | 🟢 |
| Snapshot de nome/preço/foto na linha | L521–L532 | 🟢 |
| Quantidade limitada por `CONFIG.maxQuantity` | L555, L566 | 🟢 |
| `clear()` não reinicia `nextLineId` | L570 | 🟢 |
| FAB oculto quando vazio; rótulo com contagem/total | L2799–L2805 | 🟢 |
| Re-renderização das linhas via `innerHTML` e delegação de eventos | L2816, L2915–L2918 | 🟢 |
| Foco restaurado após ações; fallbacks definidos | L2863–L2867 | 🟢 |
| Toasts de 2600 ms com timer reiniciável | L2829–L2840 | 🟢 |

## Estado Interno

- 🟢 `cart`: instância única de `Cart` criada no bootstrap (L2529); contém `lines[]` (CartLine) e `nextLineId`.
- 🟢 `CartLine`: `id`, `itemId`, `name`, `variantLabel`, `withGin`, `observation`, `unitCents`, `quantity`, `photo` (snapshots).
- 🟢 `#cartObs.value`: observação geral fora do modelo; limpa junto com `cart.clear()`.
- 🟢 Visibilidade do overlay/diálogo: `hidden`, classe `open`, `body.detail-open` (via overlays).
- 🟢 **Legado:** nada persiste entre recargas. 🟢 **Q5 (alvo):** persistir linhas e observação geral em `localStorage` com expiração curta (ex.: mesmo dia), carregar no bootstrap, limpar após o envio do pedido e degradar para memória se o storage falhar.
- 🟡 `nextLineId` cresce monotonicamente na sessão e não é resetado por `clear()`.

### Persistência local (Q5 — alvo da reimplementação)

- 🟢 Decisão: usar `localStorage` para a sacolinha, com expiração curta (ex.: mesmo dia); sem backend.
- 🟡 Formato sugerido: chave única com `{lines, generalObservation, savedAt, expiresAt}`; ao carregar, descartar se expirado ou inválido.
- 🟢 Limpeza após o envio: ao acionar o botão "Pedir no WhatsApp" (não há confirmação do envio pelo WhatsApp).
- 🟡 Se o `localStorage` estiver indisponível/cheio, o carrinho deve continuar funcionando em memória (degradação).
- 🟢 Reaproveitar pedido anterior ("pedir de novo") fica fora de escopo.

## Observabilidade

- 🟢 Nenhum log/métrica/traço; o único feedback é visual (toast, total, FAB).
- 🟢 Não há registro de pedidos ou de abandono de carrinho.

## Riscos e Lacunas

- 🟢 **Q5:** persistência local com expiração curta e limpeza após envio é requisito da reimplementação; o legado é volátil. 🟡 Formato/chave/expiração exatos a definir.
- 🟡 Chave com `|` tem risco teórico de colisão se campos contiverem o separador.
- 🟡 Re-renderizar o HTML completo das linhas pode ser custoso com carrinhos grandes (não observado).
- 🟢 Sem validação de `selection`/limites fora do `Cart` (a UI valida 1..99; `Cart.add` clampa apenas a mesclagem).
- 🟡 Sem testes automatizados; sem auditoria de acessibilidade do diálogo/FAB.
- 🟢 Alterações precisam ser replicadas no artefato raiz e no fonte.
