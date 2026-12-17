# Fluxograma — Módulo `detalhe-item`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código).
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Tela de detalhe do item, seleção de variante, opção de gin, quantidade, observação, cálculo do total do item e adição à sacolinha.

## Fluxo principal

```mermaid
flowchart TD
    A["Clique em .item (menu)"] --> B["openDetail(itemId, trigger) (L2780)"]
    B --> C{"catalog.findItem(itemId)"}
    C -->|null| D["retorna sem abrir"]
    C -->|item| E["detailTrigger = trigger; selection = new OrderSelection(item) (L597)"]
    E --> F["orderObs.value = ''"]
    F --> G["fillDetail(item) (L2744)"]
    G --> H["refreshSelection() (L2766)"]
    H --> I["openOverlay(#detail, #detailBack)"] --> J["preenche tela de detalhe"]
    J --> K["Clique em variante (radio)"]
    K --> L["selection.selectVariant(index) (L606)"]
    L --> M{"variant.allowsGin?"}
    M -->|não| N["selection.withGin = false"]
    M -->|sim| O["mantém a marcação"]
    N --> P["refreshSelection()"]
    O --> P
    P --> Q["Checkbox gin"] --> R["selection.setGin(checked) (L610)"]
    R --> S["refreshSelection()"]
    S --> T["Botões − / +"] --> U["selection.changeQuantity(±1) (L611): clamp 1..99"]
    U --> V["refreshSelection()"]
    V --> W["Botão Adicionar (L2841)"]
    W --> X["cart.add({item, variant, withGin, observation, quantity})"]
    X --> Y["closeDetail() (L2790) → foco volta ao trigger"]
    Y --> Z["refreshCartFab(); showToast('Adicionado ao pedido · Nx Nome')"]
```

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| Toda a seleção começa com `variantIndex = 0`, `quantity = 1`, `withGin = false`. | L597–L603 | 🟢 |
| `OrderSelection.variant` devolve a variante selecionada ou `null`; `ginAllowed` só é verdadeiro quando a variante atual tem `allowsGin`. | L604–L605 | 🟢 |
| Trocar para variante sem `allowsGin` desliga o gin. | L606–L609 | 🟢 |
| `setGin(on)` só aceita `true` se o gin for permitido na variante atual. | L610 | 🟢 |
| Quantidade é limitada a `CONFIG.maxQuantity = 99` e ao mínimo 1; `+`/`−` ficam desabilitados nos limites. | L611–L613, L2775–L2777, L340–L342 | 🟢 |
| `OrderSelection.unitCents` = preço da variante (ou do item, sem variante) + `ginExtraCents` se `withGin`; `totalCents` = `unitCents × quantity`. | L614–L615, L453–L456 | 🟢 |
| `fillDetail` escolhe foto ou fallback textual; esconde descrição vazia; mostra variante apenas se houver; mostra a linha de gin apenas se `item.offersGin` (alguma variante com `allowsGin`). | L2744–L2765 | 🟢 |
| `refreshSelection` bloqueia o checkbox de gin quando o item oferece gin mas a variante selecionada não permite, exibindo a dica "Disponível na opção com álcool." | L2766–L2772 | 🟢 |
| O total do botão "Adicionar ao pedido" é atualizado a cada mudança de variante, gin ou quantidade. | L2778, L355 | 🟢 |
| A observação é limpa com `Text.cleanObservation` (colapsa espaços e faz `trim`) ao adicionar; o `<textarea>` limita 200 caracteres. | L2849, L622, L347 | 🟢 |
| Após adicionar, o detalhe fecha, o FAB da sacolinha é atualizado e um toast informa quantidade + nome de pedido. | L2852–L2854 | 🟢 |
| `closeDetail` devolve o foco ao botão que abriu o detalhe; o fundo é tornado inerte enquanto o overlay está aberto. | L2790–L2796, L2724–L2741 | 🟢 |
| O nome do item exibido no detalhe é `item.name`; o nome usado no pedido é `item.orderName` (prefixo + nome). | L2759, L447, L2844 | 🟢 |
| `detailMeta` mostra `categoria · grupo` quando o grupo tem nome diferente do título da categoria. | L2758, L448–L452 | 🟢 |
| Itens sem variantes usam o preço próprio; itens com variantes exigem uma escolha (a primeira já vem marcada). | L2762–L2764, L2608–L2616, L653–L664 | 🟢 |
| O detalhe é um diálogo (`role="dialog"`, `aria-modal="true"`, `aria-labelledby="detailName"`), com fundo inerte e foco inicial no botão Voltar. | L309, L2788 | 🟢 |

## Dados relevantes 🟢

- 22 itens possuem variantes (44 variantes no total); 9 variantes/9 itens permitem gin, todos do módulo `drinks`.
- Variantes de exemplo: `Copo`/`Jarra` (sucos), `Com álcool`/`Sem álcool` (coquetéis), `Vodka`/`Sem álcool` (caipirinhas), `Sem queijo`/`Com queijo` (pastéis).
- Acréscimo fixo de gin: `CONFIG.ginExtraCents = 500` (R$ 5,00).

## Funções e métodos

| Função/método | Local | Parâmetros | Retorno |
|---|---|---|---|
| `OrderSelection.selectVariant(index)` | L606 | `index: number` | — |
| `OrderSelection.setGin(on)` | L610 | `on: boolean` | — |
| `OrderSelection.changeQuantity(delta)` | L611 | `delta: number` | — |
| `DetailView.variantsHtml(item)` | L2609 | `item: MenuItem` | HTML dos radios |
| `fillDetail(item)` | L2744 | `item: MenuItem` | — |
| `refreshSelection()` | L2766 | — | — |
| `openDetail(itemId, trigger)` | L2780 | `itemId: string`, `trigger: Element` | — |
| `closeDetail()` | L2790 | — | — |
| `addSelectionToCart()` | L2841 | — | — |
| `Text.cleanObservation(s)` | L622 | `s: string` | `string` limpa |
