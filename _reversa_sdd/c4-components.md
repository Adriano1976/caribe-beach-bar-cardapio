# C4 — Nível 3: Componentes

> Gerado pelo **Arquiteto** (Reversa 1.3.7) em 2026-12-17
> Componentes internos da Aplicação Web Estática. Diagrama em `flowchart` Mermaid com semântica C4. Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Diagrama

```mermaid
flowchart TD
    subgraph MODEL["MODEL — regras e dados, sem DOM"]
        cfg["CONFIG<br/>whatsappUrl, ginExtraCents, maxQuantity"]
        cat["MenuCatalog<br/>Category · MenuGroup · MenuItem · Variant"]
        sel["OrderSelection<br/>variante, gin, quantidade"]
        cart["Cart · CartLine<br/>linhas, quantidades, total"]
        msg["WhatsAppMessage<br/>format · orderUrl"]
        util["Money · Text<br/>formatação e normalização"]
    end

    subgraph VIEW["VIEW — funções estáticas que devolvem HTML"]
        mv["MenuView<br/>chips, preço, item, grupo, categoria, menu"]
        dv["DetailView<br/>variantes do detalhe"]
        cv["CartView<br/>linha, linhas, label do FAB"]
        esc["escapeHtml · highlightHtml"]
    end

    subgraph CTRL["CONTROLLER — único bloco que conhece o DOM"]
        cmenu["Controlador de catálogo, busca e chips<br/>uiState, renderMenu, selectCategory"]
        cdet["Controlador do detalhe e seleção<br/>openDetail, fillDetail, refreshSelection"]
        ccart["Controlador da sacolinha<br/>renderCart, handleCartAction, refreshCartFab"]
        cover["Controlador de overlays e foco<br/>openOverlay, closeOverlay, keydown"]
        boot["Bootstrap<br/>applyWhatsappLinks, renderChips, renderMenu"]
    end

    data[("MENU_DATA<br/>124 itens embutidos")]
    dom["DOM do navegador<br/>menu, chips, diálogos, FAB, toast"]
    wa["WhatsApp<br/>deep link wa.me"]

    data --> cat
    cfg --> cat
    cfg --> sel
    cfg --> cart
    cfg --> msg
    cat --> mv
    cat --> cmenu
    cmenu --> mv
    cmenu --> dom
    sel --> dv
    cdet --> sel
    cdet --> cart
    cdet --> dv
    ccart --> cart
    ccart --> cv
    ccart --> msg
    ccart --> dom
    cmenu --> cover
    cdet --> cover
    ccart --> cover
    cover --> dom
    boot --> cmenu
    boot --> ccart
    msg --> wa
    util --> cat
    util --> cart
    util --> msg
    esc --> mv
    esc --> cv
```

## Componentes

| Componente | Camada | Responsabilidade | Código (index.html) | Confiança |
|---|---|---|---|---|
| **CONFIG** | Model | Constantes de negócio: WhatsApp, acréscimo do gin e quantidade máxima | `CONFIG` L406–L410 | 🟢 |
| **Modelo de Catálogo** | Model | `MenuCatalog`, `Category`, `MenuGroup`, `MenuItem`, `Variant`; construção, preço unitário e busca | L423–L518 | 🟢 |
| **OrderSelection** | Model | Seleção em andamento (variante, gin, quantidade) e preço/total | L597–L616 | 🟢 |
| **Cart / CartLine** | Model | Sacolinha em memória, mesclagem, quantidades, subtotais e total | L521–L571 | 🟢 |
| **WhatsAppMessage** | Model | Formatação da mensagem e URL `wa.me?text=` | L574–L594 | 🟢 |
| **Money / Text** | Model | Formatação monetária, normalização de busca e limpeza de observação | L413–L419, L618–L623 | 🟢 |
| **MenuView** | View | HTML dos chips, preços, itens, grupos e categorias | L2549–L2606 | 🟢 |
| **DetailView** | View | HTML das opções de variante | L2608–L2617 | 🟢 |
| **CartView** | View | HTML das linhas da sacolinha e label do FAB | L2619–L2651 | 🟢 |
| **escapeHtml / highlightHtml** | View | Escapamento e destaque do termo buscado | L2535–L2547 | 🟢 |
| **Controlador de catálogo/busca** | Controller | `uiState`, chips, busca, contagem, estado vazio | L2668–L2721, L2871–L2883 | 🟢 |
| **Controlador do detalhe** | Controller | Abrir/preencher/atualizar/fechar o detalhe, adicionar à sacolinha | L2744–L2796, L2841–L2855, L2885–L2903 | 🟢 |
| **Controlador da sacolinha** | Controller | Renderizar linhas, ações, FAB, observação geral | L2799–L2868, L2905–L2918 | 🟢 |
| **Controlador de overlays/foco** | Controller | Fundo inerte, foco, `Esc`, armadilha de `Tab`, toast | L2724–L2741, L2829–L2840, L2920–L2937 | 🟢 |
| **Bootstrap** | Controller | Aplica links e renderiza chips, menu e FAB | L2940–L2943 | 🟢 |
| **MENU_DATA** | Data store embutido | Fonte única dos itens/fotos | L627–L2526 | 🟢 |
| **DOM** | Interface | Elementos da página e diálogos | L254–L390 | 🟢 |

## Dependências entre componentes

| Componente | Depende de | Para quê | Confiança |
|---|---|---|---|
| MenuView / DetailView / CartView | Model (dados) e `escapeHtml`/`highlightHtml` | Renderizar HTML escapado | 🟢 |
| Controlador de catálogo/busca | `MenuCatalog`, `MenuView`, DOM | Filtrar e renderizar o menu | 🟢 |
| Controlador do detalhe | `OrderSelection`, `MenuItem`, `DetailView`, `Cart`, overlay | Selecionar, calcular e adicionar | 🟢 |
| Controlador da sacolinha | `Cart`, `CartView`, `WhatsAppMessage`, DOM | Renderizar e atualizar o link do pedido | 🟢 |
| Controlador de overlays | DOM, `document` | Isolar fundo, prender/restaurar foco | 🟢 |
| WhatsAppMessage / OrderSelection / Cart | `CONFIG` | Ler URL, gin extra e limite | 🟢 |
| MenuItem | `CONFIG` e `Text` | Preço unitário e busca | 🟢 |
| Bootstrap | Controladores | Inicializar a UI | 🟢 |

## Observações

- 🟢 A separação MVC é uma convenção interna do arquivo; todos os componentes compartilham o mesmo escopo global do `<script>`.
- 🟢 As views são funções puras que recebem dados e devolvem strings; o controller é o único que acessa o DOM.
- 🟢 As dependências entre componentes estão mapeadas também em `.reversa/context/modules.json`.
- 🟡 O componente `CONTROLLER` assume que 41 ids existem no HTML; ausência de um id quebra o bootstrap.
- 🟡 O fluxo de empacotamento (fonte → artefato base64) não faz parte do runtime e não tem componente/script correspondente (lacuna).
