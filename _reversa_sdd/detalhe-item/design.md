# Detalhe do Item, Design Técnico

> Unit `detalhe-item` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `state-machines.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `OrderSelection.constructor` | `(item: MenuItem)` | instância | Estado inicial: `variantIndex=0`, `quantity=1`, `withGin=false` | 🟢 L598 |
| `OrderSelection.variant` | getter | `Variant\|null` | `null` se o item não tem variantes | 🟢 L604 |
| `OrderSelection.ginAllowed` | getter | `boolean` | `!!(variant && variant.allowsGin)` | 🟢 L605 |
| `OrderSelection.selectVariant` | `(index: number)` | `void` | Desliga `withGin` se a nova variante não permite | 🟢 L606 |
| `OrderSelection.setGin` | `(on: boolean)` | `void` | `withGin = on && ginAllowed` | 🟢 L610 |
| `OrderSelection.changeQuantity` | `(delta: number)` | `void` | Clamp 1..99 | 🟢 L611 |
| `OrderSelection.unitCents` | getter | `number` | Preço do item/variante + gin | 🟢 L614 |
| `OrderSelection.totalCents` | getter | `number` | `unitCents × quantity` | 🟢 L615 |
| `DetailView.variantsHtml` | `(item: MenuItem)` | `string` (HTML) | Radios com label/preço; primeira marcada | 🟢 L2609 |
| `fillDetail` | `(item: MenuItem)` | `void` | Foto/fallback, meta, nome, preço, descrição, variantes, gin | 🟢 L2744 |
| `refreshSelection` | `()` | `void` | Atualiza gin, preço, quantidade, total e botões | 🟢 L2766 |
| `openDetail` | `(itemId: string, trigger: Element)` | `void` | Busca item, cria seleção, limpa observação, abre overlay | 🟢 L2780 |
| `closeDetail` | `()` | `void` | Fecha overlay e restaura foco | 🟢 L2790 |
| `addSelectionToCart` | `()` | `void` | Adiciona à sacolinha, fecha, atualiza FAB, toast | 🟢 L2841 |
| `Text.cleanObservation` | `(s: string)` | `string` | Colapsa espaços e faz `trim` | 🟢 L622 |

## Fluxo Principal

1. 🟢 Clique em `.item` → delegação em `#menu` lê `data-item-id` e chama `openDetail(id, btn)` (L2875–L2878).
2. 🟢 `openDetail` busca o item (`catalog.findItem`); se `null`, retorna (L2780–L2782).
3. 🟢 Cria `selection = new OrderSelection(item)`, guarda `detailTrigger`, limpa `#orderObs` (L2783–L2785).
4. 🟢 `fillDetail(item)` preenche foto (ou fallback com o nome), `detailMeta` (`metaLabel`), nome, descrição (oculta se vazia), variantes (se houver) e a linha de gin (oculta se `!item.offersGin`) (L2744–L2765).
5. 🟢 Define `detailDesc.hidden` e `variantGroup.hidden`; `ginRow.hidden = !item.offersGin` (L2760–L2764).
6. 🟢 `refreshSelection()` aplica a seleção: gin bloqueado/habilitado, preço unitário, quantidade e total (L2766–L2779).
7. 🟢 `openOverlay(#detail, #detailBack)` exibe o diálogo, inativa o fundo e foca o botão Voltar (L2788, L2728–L2735).
8. 🟢 Interações: tipo `radio` chama `selectVariant(value)` (L2886–L2891); checkbox chama `setGin(checked)` (L2892–L2896); botões −/+ chamam `changeQuantity(±1)` (L2897–L2902).
9. 🟢 "Adicionar ao pedido" → `addSelectionToCart()`: `cart.add({item, variant, withGin, observation: cleanObservation(orderObs.value), quantity})`, `closeDetail()`, `refreshCartFab()`, `showToast(...)` (L2841–L2855).

## Fluxos Alternativos

- 🟢 **Item sem variantes:** `variantGroup` oculto; `variant` = `null`; preço vem de `item.priceCents`.
- 🟢 **Variante atual sem gin:** `ginBlocked = item.offersGin && !selection.ginAllowed`; checkbox desabilitado, linha esmaecida e dica visível (L2768–L2772).
- 🟢 **Troca de variante:** se a nova variante não permite gin, `withGin` é desligado; se permite, a marcação é preservada (L606–L609).
- 🟢 **Limites de quantidade:** `−` desabilitado em 1; `+` desabilitado em 99; `changeQuantity` aplica clamp (L2775–L2777, L611–L613).
- 🟢 **Item sem foto:** `detailImg.hidden = true`, fallback com nome (L2751–L2757).
- 🟢 **Item sem descrição:** parágrafo oculto (L2761).
- 🟢 **Fechar por Voltar/Esc:** `closeDetail` desfaz overlay, devolve foco a `detailTrigger` (se ainda no DOM) e zera `selection` (L2790–L2796, L2923–L2925).
- 🟢 **Adicionar sem seleção:** retorna sem efeito (L2842).
- 🟢 **Id inexistente:** `openDetail` retorna sem abrir (L2782).
- 🟢 **Gin em item sem variante de gin:** linha oculta (`ginRow.hidden`), pois `offersGin` é falso.

## Dependências

- 🟢 `catalogo`: `MenuItem`, `Variant`, `MenuCatalog.findItem`, `metaLabel`, `unitPriceCents`.
- 🟢 `sacolinha`: `Cart.add` e atualização do FAB; `estado` da linha mesclada.
- 🟢 `acessibilidade-navegacao`: `openOverlay`, `closeOverlay`, foco, Esc, `inert`.
- 🟢 `CONFIG.maxQuantity` e `CONFIG.ginExtraCents`; `Text.cleanObservation`.
- 🟢 DOM: `#detail`, `#detailBack`, `#detailImg`, `#detailFallback`, `#detailMeta`, `#detailName`, `#detailPrice`, `#detailDesc`, `#detailVariants`, `#variantGroup`, `#ginRow`, `#ginCheck`, `#ginHint`, `#ginPrice`, `#qtyMinus`, `#qtyPlus`, `#qtyValue`, `#orderObs`, `#addBtn`, `#orderTotal`, `#toast`.

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Seleção inicial determinística (1ª variante, qty 1, sem gin) | L598–L603 | 🟢 |
| Gin é propriedade da variante (`allowsGin`), não do rótulo | L424–L428, L604–L610 | 🟢 |
| Gin bloqueado por variante, não oculto, em item com opção de gin | L2764, L2768–L2772, L329–L336 | 🟢 |
| Quantidade limitada por `CONFIG.maxQuantity` | L611–L613, L2775–L2777 | 🟢 |
| Preço/total calculados dinamicamente em getters | L614–L615, L453–L456 | 🟢 |
| Observação limpa no momento de adicionar; limite de 200 no HTML | L2849, L622, L347 | 🟢 |
| Diálogo em tela cheia com foco preso e fundo inerte | L309, L2724–L2741, L2920–L2937 | 🟢 |
| Toast + fechamento automático ao adicionar | L2829–L2855 | 🟢 |

## Estado Interno

- 🟢 `selection`: instância de `OrderSelection` enquanto o detalhe está aberto; anulada em `closeDetail` (L2669, L2795).
- 🟢 `detailTrigger`: botão `.item` que abriu o detalhe; usado para restaurar o foco (L2670, L2783, L2793).
- 🟢 Campos de UI: `#orderObs.value` (observação), variante marcada no radio, checkbox de gin, `#qtyValue`.
- 🟢 O detalhe não persiste estado fora da sessão; recarregar perde a seleção.
- 🟢 `toastTimer` é global do controller e controla a mensagem temporária (L2671, L2835–L2840).

## Observabilidade

- 🟢 Nenhum log/métrica; o feedback ao usuário é o próprio texto do toast e o total atualizado.
- 🟢 Sem medição de erros de interação (ex.: tentativa de adicionar sem seleção).

## Riscos e Lacunas

- 🟢 **Q8:** README afirma que a opção de gin "some nos itens sem álcool"; o código desabilita/dica em variante sem álcool de item com gin e oculta apenas em itens sem gin. Decisão: manter o código; corrigir o README.
- 🟡 Dependência de `els` (41 ids): ausência de um elemento no HTML quebra `refreshSelection`/bootstrap.
- 🟡 Sem validação de dados do item (preço/variante) na abertura.
- 🟡 Sem teste automatizado do fluxo de seleção/adição; sem auditoria de acessibilidade.
- 🟢 Regras de negócio do detalhe são client-side; não há validação de servidor.
- 🟢 Alterações no artefato raiz precisam ser replicadas no fonte (duplicação).
