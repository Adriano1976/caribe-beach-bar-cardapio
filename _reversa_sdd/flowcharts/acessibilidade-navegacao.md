# Fluxograma — Módulo `acessibilidade-navegacao`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código).
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Navegação por diálogos em tela cheia, gestão de foco, teclado, fundo inerte, ARIA, toast, tema claro/escuro e redução de movimento.

## Fluxo de abertura/fechamento dos overlays

```mermaid
flowchart TD
    A["openDetail() / openCart()"] --> B["openOverlay(el, focusEl) (L2728)"]
    B --> C["el.hidden = false; el.scrollTop = 0"]
    C --> D["body.classList.add('detail-open') (overflow:hidden)"]
    D --> E["setBackgroundInert(true): header.hero, .toolbar, main, #empty, footer, .fab → inert = true"]
    E --> F["requestAnimationFrame → el.classList.add('open')"]
    F --> G["focusEl.focus(): #detailBack ou #cartBack"]
    G --> H["Teclado: Esc ou Tab"]
    H --> I{"Esc?"}
    I -->|sim| J["closeDetail() ou closeCart()"]
    I -->|não| K["Tab: coleta focáveis visíveis do overlay"]
    K --> L{"Shift+Tab no primeiro\nou Tab no último?"}
    L -->|sim| M["preventDefault(); foco no último/primeiro"]
    L -->|não| N["comportamento nativo do Tab"]
    J --> O["closeOverlay(el): remove 'open', hidden=true, remove 'detail-open', inert=false"]
    O --> P["closeDetail: foco volta ao trigger que abriu o item"]
    O --> Q["closeCart: FAB recebe foco se visível"]
```

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| A tela aberta vira um diálogo modal (`role="dialog"`, `aria-modal="true"`), rotulado por `#detailName` ou `#cartTitle`; o atributo `hidden` controla a visibilidade. | L309, L361, L136 | 🟢 |
| O fundo fica inerte (`inert`) enquanto um overlay está aberto, usando suporte nativo quando disponível (`"inert" in el`). | L2724–L2727 | 🟢 |
| O foco vai para o botão Voltar ao abrir; ao fechar o detalhe, volta ao botão do item que o abriu; ao fechar a sacolinha, volta ao FAB se ele ainda estiver visível. | L2788, L2793, L2827 | 🟢 |
| `Escape` fecha o detalhe se aberto; senão, fecha a sacolinha; o evento é capturado no `document`. | L2920–L2927 | 🟢 |
| O foco fica preso ao overlay: `Tab`/`Shift+Tab` dão a volta entre o primeiro e o último focável; são considerados `button:not([disabled])`, `a[href]`, `input:not([disabled])` e `textarea`, excluindo radios não marcados e elementos sem caixa de layout. | L2928–L2936 | 🟢 |
| O corpo recebe `.detail-open` (`overflow: hidden`), bloqueando o scroll de fundo. | L134, L2731, L2739 | 🟢 |
| O foco visível é sinalizado por `:focus-visible` em botões, itens, chips e ordem; alvos de toque têm alturas mínimas (40–58px) em vários componentes. | CSS L39, L97, L141, L197, L206, etc. | 🟢 |
| Resultado da busca e toast usam `role="status"` / `aria-live="polite"`; a quantidade selecionada é um `<output aria-live="polite">`; botões têm `aria-label` descritivo. | L279, L390, L341, L269–L279 | 🟢 |
| O toast aparece por 2600 ms; um novo toast reinicia o temporizador. | L2836–L2840 | 🟢 |
| Tema escuro é automático por `prefers-color-scheme` (sem controle manual); `prefers-reduced-motion` desliga animações, transições e o scroll suave. | L30–L32, L239, L251 | 🟢 |
| A sacolinha mantém o foco no mesmo botão de ação após plus/minus/remove; se ele sumir, foca o "−" ou o botão Voltar. "Limpar" devolve o foco ao botão Voltar. | L2863–L2867, L2911 | 🟢 |
| Os `maxlength` de observação (200) e o atributo `disabled` dos limites de quantidade reforçam as regras de negócio na interface. | L347, L340, L342, L376 | 🟢 |
| O módulo é transversal: apoia `detalhe-item`, `sacolinha`, `busca-filtros` e `catalogo`. | L2724–L2937 | 🟢 |
| Não há anúncio explícito de mudança de foco para leitores de tela além dos `aria-live` e dos rótulos; não foi observado teste com leitor de tela. | L2766–L2779, L2811–L2818 | 🟡 (inferência) |

## Comportamentos de teclado (resumo)

- 🟢 `Esc` fecha o overlay ativo.
- 🟢 `Tab` circula dentro do overlay.
- 🟢 `Enter`/`Espaço` acionam botões nativos (chips, itens, ＋/−, variantes e gin, adicionar, ordenar).
- 🟢 Radios de variante funcionam como grupo (`role="radiogroup"`); o primeiro vem marcado.
- 🟢 A busca é um `<input type="search">` com botão de limpar.

## Funções e métodos

| Função/método | Local | Papel |
|---|---|---|
| `setBackgroundInert(on)` | L2724 | liga/desliga `inert` dos elementos de fundo |
| `openOverlay(el, focusEl)` | L2728 | mostra overlay, bloqueia scroll, inativa fundo e posiciona foco |
| `closeOverlay(el)` | L2736 | esconde overlay, libera fundo e scroll |
| `openDetail` / `closeDetail` | L2780 / L2790 | ciclo do diálogo de detalhe e retorno de foco |
| `openCart` / `closeCart` | L2819 / L2823 | ciclo do diálogo da sacolinha e retorno de foco |
| listener de `keydown` | L2920–L2937 | `Esc` e armadilha de foco |
| `showToast(message)` | L2829 | mensagem temporária acessível |
