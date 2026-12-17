# ERD Completo — caribe-beach-bar-cardapio

> Gerado pelo **Arquiteto** (Reversa 1.3.7) em 2026-12-17
> Fontes: `index.html` (linhas indicadas), `data-dictionary.md`, `modules.json`. Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA
> **Atualização de validação (Revisor, 2026-12-17):** **Q13** define ids explícitos e estáveis para GRUPO e VARIANTE na reimplementação; **Q6/Q7** restringem dados de cliente/escopo; **Q2** confirma a fonte do catálogo.
>
> **Aviso de modelagem:** não há banco de dados nem schema físico. O diagrama é um **modelo conceitual** derivado das classes e do array `MENU_DATA`. Onde o código não possui chave explícita (grupos e variantes são elementos de arrays), a chave/FK é marcada como **inferida** 🟡. Fotos/banners são *value objects* embutidos, não tabelas.

## 1. Diagrama

```mermaid
erDiagram
    CATEGORIA ||--o{ GRUPO : contem
    GRUPO ||--o{ ITEM : agrupa
    ITEM ||--o{ VARIANTE : oferece
    PEDIDO ||--o{ LINHA_PEDIDO : contem
    ITEM ||--o{ LINHA_PEDIDO : origina
    VARIANTE |o--o{ LINHA_PEDIDO : especifica
    SELECAO_PEDIDO }o--|| ITEM : referencia
    SELECAO_PEDIDO }o--o| VARIANTE : seleciona

    CATEGORIA {
        string id PK
        string label
        string title
        string tag
        string sub
        string img "URL ou data URI"
        string alt
        string note "opcional, default vazio"
    }
    GRUPO {
        string grupo_id PK "inferido: categoria_id + ordem"
        string categoria_id FK
        int ordem "inferido pela posicao no array"
        string name "opcional, pode ser vazio"
        string note "opcional"
        string orderPrefix "opcional"
        string banner_src "opcional"
        string banner_alt "opcional"
    }
    ITEM {
        string id PK
        string grupo_id FK "inferido"
        string name
        string description "opcional"
        string photo_src "opcional"
        string photo_alt "opcional"
        string photo_pos "opcional"
        int priceCents "null quando ha variantes"
        string orderPrefixOverride "opcional"
    }
    VARIANTE {
        string variante_id PK "inferido: item_id + posicao"
        string item_id FK
        int posicao "inferido"
        string label
        int priceCents
        boolean allowsGin "default false"
    }
    SELECAO_PEDIDO {
        string item_id "transitorio"
        int variantIndex "default 0"
        int quantity "1..99, default 1"
        boolean withGin "default false"
    }
    PEDIDO {
        string pedido_id PK "inferido: instancia unica da sessao"
        int nextLineId "inicia em 1"
        int count "derivado"
        int totalCents "derivado"
    }
    LINHA_PEDIDO {
        int id PK "sequencial dentro da sacolinha"
        string pedido_id FK "implicito"
        string item_id FK
        string name "snapshot do orderName"
        string variantLabel "snapshot"
        boolean withGin
        string observation
        int unitCents "snapshot"
        int quantity "1..99"
        string photo_src "snapshot"
        string photo_alt "snapshot"
        string photo_pos "snapshot"
    }
    CONFIGURACAO {
        string whatsappUrl
        int ginExtraCents "500"
        int maxQuantity "99"
    }
```

## 2. Entidades e chaves

| Entidade | PK | FKs | Persistência | Origem | Confiança |
|---|---|---|---|---|---|
| **CATEGORIA** | `id` | — | Embutida em `MENU_DATA` | `Category` / array | 🟢 |
| **GRUPO** | `grupo_id` (inferido = `categoria_id` + `ordem`) | `categoria_id` → CATEGORIA | Embutida em `MENU_DATA` | `MenuGroup` / array | 🟡 (id) |
| **ITEM** | `id` | `grupo_id` → GRUPO (inferido) | Embutida em `MENU_DATA` | `MenuItem` | 🟢 id; 🟡 FK |
| **VARIANTE** | `variante_id` (inferido = `item_id` + `posicao`) | `item_id` → ITEM | Embutida em `MENU_DATA` | `Variant` / array | 🟡 (id) |
| **SELECAO_PEDIDO** | — (transitória) | `item_id` → ITEM; `variant_index` → VARIANTE | Memória da sessão | `OrderSelection` | 🟢 |
| **PEDIDO** | `pedido_id` (inferido; instância única) | — | Memória da sessão | `Cart` | 🟡 (id) |
| **LINHA_PEDIDO** | `id` (sequencial da sacolinha) | `pedido_id` (implícito) → PEDIDO; `item_id` → ITEM | Memória da sessão | `CartLine` | 🟢 id; 🟡 pedido_id |
| **CONFIGURACAO** | — (singleton) | — | Constante no código | `CONFIG` | 🟢 |

## 3. Atributos principais

### CATEGORIA
`id` (PK, string) · `label` · `title` · `tag` · `sub` · `img` · `alt` · `note` (opcional, default `""`) · `groups[]` (relação) — 🟢

### GRUPO
`grupo_id` (PK inferida) · `categoria_id` (FK) · `ordem` (posição, inferida) · `name` (pode ser vazio) · `note` · `orderPrefix` · `banner` (`src`, `alt`; opcional) · `items[]` — 🟢 (exceto id/ordem 🟡)

### ITEM
`id` (PK) · `grupo_id` (FK inferida) · `name` · `description` (default `""`) · `photo` (`src`, `alt`, `pos`; opcional) · `priceCents` (int ou `null`) · `variants[]` · `orderPrefix` (override opcional; na prática 1 item) — 🟢

**Atributos derivados (não persistidos):** `hasVariants`, `offersGin`, `orderName` (`orderPrefix + name`), `metaLabel` (`categoryTitle` ou `categoryTitle · groupName`), preço unitário (preço da variante/item + gin) — 🟢

### VARIANTE
`variante_id` (PK inferida) · `item_id` (FK) · `posicao` (inferida) · `label` · `priceCents` · `allowsGin` (default `false`) — 🟢 (exceto id/posição 🟡)

### SELECAO_PEDIDO (transitória)
`item` (→ ITEM) · `variantIndex` (índice; default 0) · `quantity` (1..99; default 1) · `withGin` (default `false`) — 🟢
Derivados: `variant`, `ginAllowed`, `unitCents`, `totalCents`.

### PEDIDO / Sacolinha (transitória)
`lines[]` (→ LINHA_PEDIDO) · `nextLineId` (inicia em 1) — 🟢
Derivados: `count` (soma das quantidades), `totalCents` (soma dos subtotais), `isEmpty` (`lines.length === 0`).

### LINHA_PEDIDO (transitória)
`id` (PK) · `itemId` (FK) · `name` (snapshot do `orderName`) · `variantLabel` (snapshot) · `withGin` · `observation` · `unitCents` (snapshot) · `quantity` (1..99) · `photo` (snapshot; opcional) — 🟢
Derivados: `key` (`itemId|variantLabel|gin|observation`), `subtotalCents` (`unitCents × quantity`), `extrasLabel`.

### CONFIGURACAO (singleton)
`whatsappUrl` (string) · `ginExtraCents` (int, 500) · `maxQuantity` (int, 99) · objeto congelado — 🟢

## 4. Cardinalidades

| Relação | Cardinalidade | Regra | Confiança |
|---|---|---|---|
| CATEGORIA–GRUPO | 1:N | Categoria tem 0..N grupos (no catálogo: 1..4); grupo pertence a exatamente 1 categoria. | 🟢 |
| GRUPO–ITEM | 1:N | Grupo tem 0..N itens; item pertence a exatamente 1 grupo. | 🟢 |
| ITEM–VARIANTE | 1:N (0..N) | Item tem 0..N variantes (22 itens têm variantes; 44 variantes no total). | 🟢 |
| PEDIDO–LINHA_PEDIDO | 1:N (0..N) | Pedido tem 0..N linhas; linha pertence a 1 pedido (em memória). | 🟢 (pedido único) |
| ITEM–LINHA_PEDIDO | 1:N (0..N) | Um item pode aparecer em várias linhas/pedidos. | 🟢 |
| VARIANTE–LINHA_PEDIDO | 0..1 : 0..N | Linha pode ter 0 ou 1 variante (snapshot); uma variante pode aparecer em várias linhas. | 🟢 |
| SELECAO_PEDIDO–ITEM | N:1 | Cada seleção referencia 1 item. | 🟢 |
| SELECAO_PEDIDO–VARIANTE | N:0..1 | Seleção referencia 0 ou 1 variante. | 🟢 |
| CONFIGURACAO | 1:1 | Singleton usado por item, seleção, sacolinha e mensagem. | 🟢 |

## 5. Value objects embutidos (não são tabelas)

| Value object | Onde fica | Campos | Confiança |
|---|---|---|---|
| **Foto do item** | `ITEM.photo` | `src`, `alt`, `pos` | 🟢 |
| **Banner do grupo** | `GRUPO.banner` | `src`, `alt` (sem `pos`) | 🟢 |
| **Imagem da categoria** | `CATEGORIA.img` + `CATEGORIA.alt` | string + alt | 🟢 |
| **Extras da linha** | derivado de `LINHA_PEDIDO` | `variantLabel`, "com gin" | 🟢 |
| **Mensagem de pedido** | derivada em tempo de execução (`WhatsAppMessage`) | texto e URL | 🟢 |

## 6. Persistência e integridade

- 🟢 **Sem banco/schema físico:** os dados do catálogo vivem em `MENU_DATA` (L627–L2526); a sacolinha existe só em memória.
- 🟢 **Integridade por convenção:** ids de item únicos (124/124); preços em centavos; `priceCents` null quando há variantes; `orderPrefix` item > grupo; `allowsGin` por variante.
- 🟢 **Sem validação em runtime** de ids duplicados, preços, campos obrigatórios ou referências.
- 🟢 **Snapshot:** `LINHA_PEDIDO` copia nome, preço unitário, variante e foto no momento da inclusão; não recalcula se o catálogo mudar.
- 🟡 **Modelagem inferida:** `grupo_id`, `ordem`, `variante_id`, `posicao`, `pedido_id` são chaves de modelagem para o ERD; não existem como campos no código.

## 7. Lacunas

- 🟢 **Q13:** na reimplementação, `GRUPO` e `VARIANTE` terão ids explícitos e estáveis; o legado usa posição no array.
- 🟢 **Q7:** status, estoque e disponibilidade ficam fora do escopo confirmado.
- 🟢 **Q6/Q7:** sem campos estruturados de cliente/pagamento/histórico; apenas observação livre; escopo restrito.
- 🟢 **Q2:** fonte autoritativa = transcrição do cardápio físico (2026-12-12); atualização manual pelo desenvolvedor; preços a conferir item a item.
