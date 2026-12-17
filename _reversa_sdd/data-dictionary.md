# Dicionário de Dados — caribe-beach-bar-cardapio

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fontes: `index.html` (linhas indicadas; em `fonte/index.html`, subtraia 10) e análise programática de `MENU_DATA`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA
> **Atualização de validação (Revisor, 2026-12-17):** **Q13** exige validação em build/teste e ids explícitos/estáveis para grupos e variantes; **Q5** adiciona persistência local da sacolinha; **Q2** confirma a fonte do catálogo.
>
> Convenções de tipo: JavaScript dinâmico; "string" = `String`; "int" = número inteiro. **Todos os preços são inteiros em centavos.**

## 1. Estrutura geral

🟢 Não há banco de dados, ORM ou schema externo. Os dados vivem em duas formas:

1. **Dados literais** `MENU_DATA` (array de categorias), L627–L2526, consumido na construção de objetos de domínio.
2. **Estado em memória** (instâncias de `MenuCatalog`, `Cart` e `OrderSelection`), perdido ao recarregar a página.

🟢 A árvore de domínio é: `Category 1:N MenuGroup 1:N MenuItem 1:N Variant`; itens têm `photo` opcional (0..1); o pedido é `Cart 1:N CartLine`.

## 2. `MENU_DATA` — dados do catálogo

### 2.1 Categoria (CategoryData)

| Campo | Tipo | Obrigatório | Default | Observação | Confiança |
|---|---|---|---|---|---|
| `id` | string | sim | — | Identificador estável (slug); usado em `#sec-<id>` e `data-cat` | 🟢 |
| `label` | string | sim | — | Rótulo do chip de categoria | 🟢 |
| `title` | string | sim | — | Título exibido na seção; compõe o texto de busca | 🟢 |
| `tag` | string | sim | — | Tag exibida na capa da seção | 🟢 |
| `sub` | string | sim | — | Frase de apoio da capa | 🟢 |
| `img` | string | sim | — | URL/data URI da imagem de capa | 🟢 |
| `alt` | string | sim | — | Texto alternativo da imagem | 🟢 |
| `note` | string | não | `""` | Nota da seção (via `data.note \|\| ""`) | 🟢 |
| `groups` | array<GroupData> | sim | — | Grupos da categoria | 🟢 |

### 2.2 Grupo (GroupData)

| Campo | Tipo | Obrigatório | Default | Observação | Confiança |
|---|---|---|---|---|---|
| `name` | string | não | `""` | Nome do grupo; compõe o texto de busca; pode ser vazio (Almoço, Petiscos) | 🟢 |
| `note` | string | não | `""` | Nota exibida abaixo do título do grupo | 🟢 |
| `orderPrefix` | string | não | `""` | Prefixo aplicado aos itens do grupo no nome de pedido | 🟢 |
| `banner` | `{src, alt}` | não | `null` | Imagem de destaque do grupo (sem `pos`) | 🟢 |
| `items` | array<ItemData> | sim | — | Itens do grupo | 🟢 |

### 2.3 Item (ItemData)

| Campo | Tipo | Obrigatório | Default | Observação | Confiança |
|---|---|---|---|---|---|
| `id` | string | sim | — | Identificador único (124 ids únicos) | 🟢 |
| `name` | string | sim | — | Nome exibido | 🟢 |
| `description` | string | não | `""` | Descrição; vazia em 101 de 124 itens | 🟢 |
| `photo` | `{src, alt, pos}` | não | `null` | Foto principal | 🟢 |
| `priceCents` | int \| null | sim | — | Preço em centavos; `null` quando há variantes (22 itens) | 🟢 |
| `variants` | array<VariantData> | não | `[]` | Opções do item (44 variantes no total) | 🟢 |
| `orderPrefix` | string | não | herda do grupo | Sobrescreve o prefixo do grupo (1 item: `caldinho-pasteis-misto-presunto-e-queijo` usa `"Pastel "`) | 🟢 |

### 2.4 Variante (VariantData)

| Campo | Tipo | Obrigatório | Default | Observação | Confiança |
|---|---|---|---|---|---|
| `label` | string | sim | — | Rótulo exibido (ex.: "Copo", "Jarra", "Com álcool") | 🟢 |
| `priceCents` | int | sim | — | Preço da variante em centavos | 🟢 |
| `allowsGin` | boolean | não (presente em 44/44) | `false` | Permite acréscimo de gin nesta variante | 🟢 |

### 2.5 Foto e banner

| Estrutura | Campo | Tipo | Obrigatório | Observação | Confiança |
|---|---|---|---|---|---|
| `photo` | `src` | string | sim | URL/data URI | 🟢 |
| `photo` | `alt` | string | sim | Texto alternativo | 🟢 |
| `photo` | `pos` | string | sim (presente) | `object-position` CSS (ex.: `"50% 60%"`) | 🟢 |
| `banner` | `src` | string | sim | URL/data URI | 🟢 |
| `banner` | `alt` | string | sim | Texto alternativo | 🟢 |

### 2.6 Catálogo: contagens e conteúdo

| Categoria (`id`) | Rótulo | Grupos | Itens | Nota |
|---|---|---|---|---|
| `sucos` | Sucos | 2 (Sucos de polpa, Sucos de fruta) | 10 | — |
| `almoco` | Almoço | 1 | 13 | "Os almoços servem de duas a três pessoas — perfeitos para dividir com a família à beira-mar." |
| `petiscos` | Petiscos | 1 | 24 | — |
| `drinks` | Coquetéis & Drinks | 2 (Batidas & coquetéis, Drinks & caipirinhas) | 9 | "Drink com gin: acréscimo de R$ 5,00." |
| `bebidas` | Bebidas | 4 (Cervejas, Refrigerantes e diversos, Destilados, Vinhos e ice) | 48 | — |
| `caldinho` | Caldinho, Pastéis & Porções | 3 (Caldinho, Pastéis, Porções) | 20 | — |

🟢 Totais: **6 categorias, 13 grupos, 124 itens, 44 variantes, 22 itens com variantes, 102 itens com preço próprio, 124 fotos, 1 banner (grupo Pastéis), 23 descrições preenchidas, 9 variantes/9 itens com gin, 30 itens com prefixo de pedido, preços de 400 a 16000 centavos.**

🟢 Frequência de labels de variante: `Copo` 10, `Jarra` 10, `Com álcool` 4, `Sem álcool` 9, `Vodka` 5, `Sem queijo` 3, `Com queijo` 3.

🟢 Prefixos de pedido: `"Suco de "` (10 itens), `"Caldinho de "` (6), `"Pastel de "` (7, sendo 1 substituído por `"Pastel "`), `"Porção de "` (7).

🟢 Notas de grupo: "Com ou sem álcool." (Batidas & coquetéis) e "Com vodka ou sem álcool." (Drinks & caipirinhas).

## 3. Classes de domínio (instâncias em memória)

### 3.1 `CONFIG` (L406–L410)

| Campo | Tipo | Valor | Observação | Confiança |
|---|---|---|---|---|
| `whatsappUrl` | string | `https://wa.me/+5579998497510` | URL única do WhatsApp | 🟢 |
| `ginExtraCents` | int | `500` | Acréscimo do gin (R$ 5,00) | 🟢 |
| `maxQuantity` | int | `99` | Limite de quantidade | 🟢 |

🟢 `CONFIG` é congelado com `Object.freeze` (imutável em tempo de execução).

### 3.2 `Category` (L476–L489)

| Campo | Tipo | Origem/Default | Observação | Confiança |
|---|---|---|---|---|
| `id` | string | `data.id` | — | 🟢 |
| `label` | string | `data.label` | — | 🟢 |
| `title` | string | `data.title` | — | 🟢 |
| `tag` | string | `data.tag` | — | 🟢 |
| `sub` | string | `data.sub` | — | 🟢 |
| `img` | string | `data.img` | — | 🟢 |
| `alt` | string | `data.alt` | — | 🟢 |
| `note` | string | `data.note \|\| ""` | — | 🟢 |
| `groups` | `MenuGroup[]` | `data.groups.map(g => new MenuGroup(g, this.title))` | — | 🟢 |
| `itemCount` (getter) | int | soma `group.items.length` | usada nos chips e no total | 🟢 |

### 3.3 `MenuGroup` (L465–L474)

| Campo | Tipo | Origem/Default | Observação | Confiança |
|---|---|---|---|---|
| `name` | string | `data.name \|\| ""` | — | 🟢 |
| `note` | string | `data.note \|\| ""` | — | 🟢 |
| `banner` | objeto \| null | `data.banner \|\| null` | `{src, alt}` | 🟢 |
| `items` | `MenuItem[]` | `data.items.map(...)` | recebe `categoryTitle`, `groupName` e `orderPrefix` | 🟢 |

### 3.4 `MenuItem` (L433–L463)

| Campo | Tipo | Origem/Default | Observação | Confiança |
|---|---|---|---|---|
| `id` | string | `data.id` | — | 🟢 |
| `name` | string | `data.name` | — | 🟢 |
| `description` | string | `data.description \|\| ""` | — | 🟢 |
| `photo` | objeto \| null | `data.photo \|\| null` | — | 🟢 |
| `priceCents` | int \| null | `data.priceCents` | `null` se variantes | 🟢 |
| `variants` | `Variant[]` | `(data.variants \|\| []).map(...)` | — | 🟢 |
| `orderPrefix` | string | `data.orderPrefix` se definido; senão `context.orderPrefix` | — | 🟢 |
| `categoryTitle` | string | contexto | — | 🟢 |
| `groupName` | string | contexto | — | 🟢 |
| `hasVariants` (getter) | boolean | `variants.length > 0` | — | 🟢 |
| `offersGin` (getter) | boolean | alguma variante com `allowsGin` | — | 🟢 |
| `orderName` (getter) | string | `orderPrefix + name` | nome usado na sacolinha/WhatsApp | 🟢 |
| `metaLabel` (getter) | string | `categoryTitle` ou `categoryTitle + " · " + groupName` | rótulo do detalhe | 🟢 |

Métodos: `unitPriceCents(variant, withGin)` (L453) e `matches(normalizedQuery)` (L457).

### 3.5 `Variant` (L423–L429)

| Campo | Tipo | Origem/Default | Observação | Confiança |
|---|---|---|---|---|
| `label` | string | `data.label` | — | 🟢 |
| `priceCents` | int | `data.priceCents` | — | 🟢 |
| `allowsGin` | boolean | `data.allowsGin` (default `false`) | — | 🟢 |

### 3.6 `CartLine` (L521–L543)

| Campo | Tipo | Origem | Observação | Confiança |
|---|---|---|---|---|
| `id` | int | `Cart.nextLineId` | identifica a linha na UI | 🟢 |
| `itemId` | string | `item.id` | — | 🟢 |
| `name` | string | `item.orderName` | snapshot | 🟢 |
| `variantLabel` | string | `variant?.label` ou `""` | — | 🟢 |
| `withGin` | boolean | seleção | — | 🟢 |
| `observation` | string | seleção limpa | — | 🟢 |
| `unitCents` | int | `item.unitPriceCents(variant, withGin)` | snapshot | 🟢 |
| `quantity` | int | seleção (1..99) | — | 🟢 |
| `photo` | objeto \| null | `item.photo` | — | 🟢 |
| `key` (getter) | string | `[itemId, variantLabel, withGin?"gin":"", observation].join("\|")` | chave de mesclagem | 🟢 |
| `subtotalCents` (getter) | int | `unitCents * quantity` | — | 🟢 |
| `extrasLabel` (getter) | string[] | `[variantLabel?, "com gin"?]` | — | 🟢 |

### 3.7 `Cart` (L546–L571)

| Campo | Tipo | Default | Observação | Confiança |
|---|---|---|---|---|
| `lines` | `CartLine[]` | `[]` | linhas do pedido | 🟢 |
| `nextLineId` | int | `1` | incrementa só em linha nova; `clear()` não reinicia | 🟢 |
| `count` (getter) | int | soma de `quantity` | não é o número de linhas | 🟢 |
| `totalCents` (getter) | int | soma dos subtotais | — | 🟢 |
| `isEmpty` (getter) | boolean | `lines.length === 0` | — | 🟢 |

Métodos: `add`, `findLine`, `changeQuantity`, `remove`, `clear`.

### 3.8 `OrderSelection` (L597–L616)

| Campo | Tipo | Default | Observação | Confiança |
|---|---|---|---|---|
| `item` | `MenuItem` | construtor | — | 🟢 |
| `variantIndex` | int | `0` | índice da variante escolhida | 🟢 |
| `quantity` | int | `1` | clamp 1..99 | 🟢 |
| `withGin` | boolean | `false` | só verdadeiro se a variante permitir | 🟢 |
| `variant` (getter) | `Variant \| null` | — | `null` se o item não tiver variantes | 🟢 |
| `ginAllowed` (getter) | boolean | — | `variant && variant.allowsGin` | 🟢 |
| `unitCents` (getter) | int | — | preço base + gin | 🟢 |
| `totalCents` (getter) | int | — | `unitCents * quantity` | 🟢 |

### 3.9 Classes utilitárias

| Classe | Método | Entrada | Saída | Confiança |
|---|---|---|---|---|
| `Money` | `format(cents)` | int (centavos) | string pt-BR `R$ 1.234,56` | 🟢 |
| `Text` | `normalize(s)` | string | string minúscula sem acentos | 🟢 |
| `Text` | `cleanObservation(s)` | string | string com espaços colapsados e `trim` | 🟢 |
| `WhatsAppMessage` | `format(cart, generalObservation)` | `Cart`, string | texto da mensagem | 🟢 |
| `WhatsAppMessage` | `orderUrl(cart, generalObservation)` | `Cart`, string | URL `wa.me` + `?text=` | 🟢 |

## 4. Estado de interface e estado global

| Nome | Tipo | Valor inicial | Onde | Confiança |
|---|---|---|---|---|
| `uiState.categoryId` | string | `"todos"` | L2668 | 🟢 |
| `uiState.query` | string | `""` | L2668 | 🟢 |
| `selection` | `OrderSelection \| null` | `null` | L2669 | 🟢 |
| `detailTrigger` | `Element \| null` | `null` | L2670 | 🟢 |
| `toastTimer` | timer \| null | `null` | L2671 | 🟢 |
| `els` | mapa id→elemento | 41 ids (sem duplicatas) | L2657–L2666 | 🟢 |
| `orderObs` (DOM) | texto | `""` | `<textarea>` L347 | 🟢 |
| `cartObs` (DOM) | texto | `""` | `<textarea>` L376 | 🟢 |
| `catalog` | `MenuCatalog` | construído | L2528 | 🟢 |
| `cart` | `Cart` | construído | L2529 | 🟢 |

## 5. Regras de validação e transformação

| Regra | Implementação | Confiança |
|---|---|---|
| Quantidade mínima 1 e máxima 99 | `OrderSelection.changeQuantity` (clamp) e botões desabilitados nos limites; `Cart.add` limita quantidade mesclada a 99; `Cart.changeQuantity` remove linha ao chegar a ≤ 0 | 🟢 |
| Gin só na variante que permite | `ginAllowed` e `setGin`; `selectVariant` desliga gin ao trocar para variante sem permissão; UI desabilita e mostra dica | 🟢 |
| Observação com `trim`/espaços colapsados | `Text.cleanObservation` no item (ao adicionar) e na observação geral (ao formatar) | 🟢 |
| Limite de 200 caracteres nas observações | atributo HTML `maxlength="200"` (sem validação JS) | 🟢 |
| Preço total | centavos inteiros; formatação só na camada de exibição | 🟢 |
| Item sem variantes | usa `priceCents` do item | 🟢 |
| Item com variantes | `priceCents` é `null` e o preço vem da variante escolhida | 🟢 |
| Nomes de pedido | `orderPrefix + name`; prefixo do item sobrepõe o do grupo | 🟢 |
| Descrição opcional | vazia → campo oculto no detalhe e omitido na lista | 🟢 |
| Foto opcional | fallback textual no detalhe; sem thumb na lista; inicial do nome na sacolinha | 🟢 |
| Busca sem acento/caixa | `Text.normalize` sobre query e texto | 🟢 |
| Ids de itens | únicos na amostra (124/124); não há validação em runtime | 🟢 |
| Números/valores negativos | não há validação explícita; dados atuais são não negativos | 🟡 |

## 6. Dados fora da aplicação

- `fotos-originais/` (58 arquivos) e `docs/informacoes-coletadas.md` guardam material de pesquisa/origem; não são carregados pelo app. 🟢
- `fotos-originais/testes-fundo/` contém 2 JSON com metadados de geração de imagem; não referenciados. 🟢

## 7. Lacunas de dados

- 🟢 **Q2:** a fonte autoritativa é a transcrição do cardápio físico (2026-12-12), materializada em `MENU_DATA`; preços a conferir item a item.
- 🟢 **Q13:** na reimplementação, validar em build/teste (ids únicos, preço presente/não negativo, variantes completas, foto existente).
- 🟢 **Q5:** na reimplementação, persistir a sacolinha em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após o envio; pedidos não são armazenados em backend.
- 🔴 Não há registro de data/versão do cardápio (preço e item mudam apenas por edição do HTML).
