# Máquinas de Estado — caribe-beach-bar-cardapio

> Gerado pelo **Detetive** (Reversa 1.3.7) em 2026-12-17
> Fontes: `index.html` (linhas indicadas), `fonte/index.html` (subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA
> **Atualização de validação (Revisor, 2026-12-17):** **Q5** adiciona persistência local da sacolinha (`localStorage`, expiração curta, limpeza após envio); as demais máquinas permanecem.

## 0. Premissa

🟢 Não existe entidade persistida com campo `status`/`estado` no sistema. Todas as máquinas abaixo são **derivadas** do estado em memória (`OrderSelection`, `Cart`, `uiState`, variáveis de UI) e de atributos do DOM (`hidden`, classes, `inert`). Elas existem para explicar o comportamento observável do fluxo do pedido.

## 1. Seleção de pedido (tela de detalhe)

🟢 `OrderSelection` nasce em `openDetail` com `variantIndex = 0`, `quantity = 1`, `withGin = false` (L598–L603). O objeto é descartado quando o detalhe fecha (`selection = null`, L2795) ou ao adicionar (`closeDetail`, L2852).

```mermaid
stateDiagram-v2
    [*] --> NaoIniciada
    NaoIniciada --> Ativa : openDetail(item)
    Ativa --> Ativa : selectVariant(i)
    Ativa --> Ativa : setGin(on) [ginAllowed]
    Ativa --> Ativa : changeQuantity(delta) [resultado em 1..99]
    Ativa --> Adicionada : addSelectionToCart()
    Adicionada --> Encerrada : closeDetail() (mesmo handler)
    Ativa --> Encerrada : closeDetail() [Voltar, Esc]
    Encerrada --> [*]
```

| Transição | Gatilho | Guarda/ação | Evidência |
|---|---|---|---|
| Não iniciada → Ativa | clique em item | `selection = new OrderSelection(item)` | L2780–L2789 |
| Ativa → Ativa | troca de variante | `selectVariant(index)`; se a nova variante não permite gin, `withGin = false` | L606–L609, L2886–L2891 |
| Ativa → Ativa | checkbox de gin | `setGin(on)`; só aceita `true` com `ginAllowed` | L610, L2892–L2896 |
| Ativa → Ativa | botões −/+ | `changeQuantity(±1)`, clamp 1..99 | L611–L613, L2897–L2902 |
| Ativa → Adicionada | botão Adicionar | `cart.add({...})`, `closeDetail()`, `refreshCartFab()`, toast | L2841–L2855 |
| Ativa → Encerrada | Voltar/Esc | `closeDetail()` | L2790–L2796 |
| Adicionada → Encerrada | fim do handler | `closeDetail()` já é chamado dentro de `addSelectionToCart` | L2852 |

**Invariantes 🟢**
- `variantIndex` sempre aponta para uma variante existente; item sem variantes tem `variant = null`.
- `withGin` só pode ser `true` se `ginAllowed`.
- `quantity` está sempre em [1, 99].
- `unitCents` é calculado dinamicamente; não é armazenado na seleção.

## 2. Overlay (detalhe / sacolinha)

🟢 Os dois diálogos (`#detail` e `#cart`) usam o mesmo ciclo de abertura/fechamento (L2728–L2741), com `hidden`, classe `open`, `body.detail-open`, `inert` no fundo e posicionamento de foco. Na UI normal, só há um overlay aberto por vez.

```mermaid
stateDiagram-v2
    [*] --> Fechado
    Fechado --> Abrindo : openOverlay(el, focusEl)
    Abrindo --> Aberto : requestAnimationFrame adiciona classe open
    Aberto --> Fechado : closeOverlay(el) [Voltar / Esc]
```

| Estado | DOM | Foco | Evidência |
|---|---|---|---|
| Fechado | `hidden` presente, sem classe `open`, sem `body.detail-open` | livre | L136, L2736–L2741 |
| Abrindo | `hidden = false`, `scrollTop = 0`, `body.detail-open` adicionada, fundo inerte | `focusEl.focus()` (Voltar) | L2728–L2735 |
| Aberto | classe `open` adicionada no próximo frame | preso no overlay (Tab) ou no diálogo | L2733, L2920–L2937 |

**Regras de saída 🟢**
- `Esc`: fecha detalhe se aberto, senão sacolinha (L2920–L2927).
- Botão Voltar: `closeDetail`/`closeCart`.
- `closeDetail` devolve foco ao botão do item que abriu (`detailTrigger`), se ainda existir (L2790–L2796).
- `closeCart` devolve foco ao FAB se ainda visível (L2823–L2828).
- `setBackgroundInert` aplica `inert` em `header.hero, .toolbar, main, #empty, footer, .fab` quando o navegador suporta (L2724–L2727).

## 3. Sacolinha e linhas

### 3.1 Sacolinha (Cart)

🟢 O estado é derivado de `cart.lines` (`isEmpty`, `count`, `totalCents`, L548–L550).

```mermaid
stateDiagram-v2
    [*] --> Vazia
    Vazia --> ComItens : cart.add(selection) [chave nova]
    ComItens --> ComItens : cart.add(selection) [nova linha ou mesclagem]
    ComItens --> ComItens : changeQuantity/ remove [ainda restam linhas]
    ComItens --> Vazia : remover a última linha
    ComItens --> Vazia : cart.clear()
    Vazia --> Vazia : cart.clear()
```

| Transição | Gatilho | Efeito | Evidência |
|---|---|---|---|
| Vazia → ComItens | `addSelectionToCart` | cria linha, mostra FAB, toast | L2841–L2855, L2799–L2805 |
| ComItens → ComItens | add de chave igual | soma quantidade (máx. 99) | L551–L560 |
| ComItens → ComItens | add de chave nova | acrescenta linha, incrementa id | L558–L560 |
| ComItens → ComItens | plus/minus/remove | re-renderiza, atualiza FAB e foco | L2856–L2868 |
| ComItens → Vazia | quantidade ≤ 0 na última linha | remove linha | L563–L569 |
| ComItens → Vazia | Limpar pedido | `cart.clear()`, limpa observação geral | L570, L2907–L2913 |

### 3.2 Linha de sacolinha (CartLine)

🟢 Linhas são objetos mutáveis quanto a `quantity`; a chave de identidade é `itemId|variantLabel|withGin|observation` (L533–L535).

```mermaid
stateDiagram-v2
    [*] --> Ativa : add(chave nova)
    Ativa --> Ativa : add(chave igual) [soma quantidade, máx. 99]
    Ativa --> Ativa : changeQuantity [resultado em 1..99]
    Ativa --> Removida : changeQuantity [resultado <= 0]
    Ativa --> Removida : remove()
    Ativa --> Removida : clear()
    Removida --> [*]
```

**Invariantes 🟢**
- `quantity` de linha ativa está em [1, 99].
- `key` é estável para a linha (os campos que a compõem não mudam após a criação; só a quantidade muda).
- `subtotalCents = unitCents × quantity`.
- Linhas não persistem entre recargas; `nextLineId` não volta a 1 com `clear()`.

## 4. Filtro e busca (estado de UI)

🟢 `uiState = { categoryId: "todos", query: "" }` (L2668). Categoria e busca são independentes e cumulativas.

```mermaid
stateDiagram-v2
    [*] --> TodosSemBusca
    TodosSemBusca --> TodosComBusca : input com texto
    TodosComBusca --> TodosSemBusca : input vazio / clearQ
    TodosSemBusca --> CategoriaSemBusca : chip de categoria
    CategoriaSemBusca --> CategoriaComBusca : input com texto
    CategoriaComBusca --> CategoriaSemBusca : input vazio / clearQ
    CategoriaComBusca --> CategoriaComBusca : input com texto
    CategoriaSemBusca --> TodosSemBusca : chip "Tudo"
    CategoriaComBusca --> TodosComBusca : chip "Tudo"
    TodosComBusca --> TodosComBusca : input com texto
    CategoriaComBusca --> CategoriaComBusca : chip da mesma categoria
    TodosSemBusca --> TodosSemBusca : resetMenu
    CategoriaSemBusca --> TodosSemBusca : resetMenu
    CategoriaComBusca --> TodosSemBusca : resetMenu
    TodosComBusca --> TodosSemBusca : resetMenu
```

**Transições e efeitos 🟢**
- `input` em `#q`: `uiState.query = valor`; `renderMenu()` (L2879).
- `clearQ`: limpa `#q` e `uiState.query`; renderiza; foca o campo (L2880–L2882).
- Chip: `selectCategory(id)` atualiza `categoryId`, atualiza `aria-pressed` e renderiza; se id ≠ "todos", rola até `#sec-<id>` (L2706–L2714, L2871–L2874).
- `resetAll`: `resetMenu()` limpa query e volta para "todos" (L2715–L2721, L2883).

## 5. Toast

```mermaid
stateDiagram-v2
    [*] --> Oculto
    Oculto --> Visivel : showToast(msg)
    Visivel --> Visivel : showToast(nova msg) [reinicia o timer]
    Visivel --> Oculto : após 2600 ms
```

🟢 `showToast` define o texto, exibe, remove/reaplica a classe `show` para reiniciar a animação e agenda `hidden = true` em 2600 ms; um novo toast cancela o timer anterior (L2829–L2840).

## 6. Tema e movimento (não são estado de aplicação)

🟡 `prefers-color-scheme` e `prefers-reduced-motion` determinam aparência/comportamento via CSS; não há alternância em tempo de execução nem armazenamento de preferência (L30–L32, L239, L251).

## 7. Lacunas e observações

| Item | Confiança | Descrição |
|---|---|---|
| Persistência de estado | 🟢 (Q5) | Na reimplementação, a sacolinha persiste em `localStorage` com expiração curta e limpeza após envio; o legado não persiste. |
| Histórico/URL | 🔴 | Overlays não alteram URL/histórico; o botão Voltar do navegador sai da página/volta a navegação anterior, não fecha o overlay. |
| Linhas mutáveis | 🟢 | A linha guarda snapshot de preço/nome/foto; alterações futuras do catálogo não recalculam linhas já adicionadas. |
| Contador de ids | 🟢 | `nextLineId` não reinicia com `clear()`. |
| Overlay simultâneo | 🟡 | A UI impede abrir outro overlay com o fundo inerte, mas o código não bloqueia dois `openOverlay` programáticos. |
| Estado de item no catálogo | 🟢 | Não existe status de disponibilidade/esgotado/ativo; todos os itens do array são exibidos. |
