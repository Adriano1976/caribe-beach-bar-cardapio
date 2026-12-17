# Análise de Código — caribe-beach-bar-cardapio

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Código analisado: `index.html` (**2.946 linhas**: 227 de CSS, 2.551 de JavaScript) e `fonte/index.html` (**2.936 linhas**, mesmo CSS e JavaScript). Neste documento, as linhas são do `index.html` raiz; no `fonte/index.html`, subtraia 10.
> Artefatos irmãos: `inventory.md`, `dependencies.md`, `soul.md`, `data-dictionary.md`, `flowcharts/<modulo>.md`, `.reversa/context/modules.json`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## 1. Arquitetura e organização

🟢 Aplicação de **página única** com HTML, CSS e JavaScript **inline** em um arquivo. Não há framework, bundler, backend, banco, storage de navegador, `fetch`/XHR, service worker, `try`/`catch` ou `console`.

🟢 O código declara três camadas no próprio cabeçalho (L394–L400):

| Camada | Faixa | Conteúdo |
|---|---|---|
| **MODEL** | L402–L2526 | `CONFIG`, `Money`, `Variant`, `MenuItem`, `MenuGroup`, `Category`, `MenuCatalog`, `CartLine`, `Cart`, `WhatsAppMessage`, `OrderSelection`, `Text` e `MENU_DATA` |
| **VIEW** | L2531–L2651 | `escapeHtml`, `highlightHtml`, `MenuView`, `DetailView`, `CartView` (funções estáticas que devolvem HTML) |
| **CONTROLLER** | L2653–L2944 | `els`, `uiState`, handlers, overlays, delegação de eventos, `keydown` e bootstrap |

🟢 **Bootstrap** (L2940–L2943): `applyWhatsappLinks()` → `renderChips()` → `renderMenu()` → `refreshCartFab()`.
🟢 **Instâncias globais** (L2528–L2529): `catalog = new MenuCatalog(MENU_DATA.map(...))` e `cart = new Cart()`.
🟢 **Renderização**: o controller reescreve `innerHTML` de `#menu`, `#chips`, `#detailVariants` e `#cartLines`; o restante é atualizado por propriedades de DOM. Eventos de listas re-renderizadas usam delegação (`closest`).

## 2. Módulos analisados

| Módulo | Onde (linhas do index) | Responsabilidade | Depende de | Complexidade |
|---|---|---|---|---|
| `catalogo` | Model L404–L623; dados L627–L2526; View L2531–L2606 | Estrutura e renderização do catálogo (categoria → grupo → item → variante) e preços | — | Média |
| `busca-filtros` | Model L457–L518; View L2540–L2605; Controller L2668–L2721 | Busca normalizada, filtro por categoria, chips, contagem e estado vazio | `catalogo` | Média |
| `detalhe-item` | Model L597–L616; View L2608–L2617; Controller L2744–L2796 | Diálogo de detalhe, variantes, gin, quantidade e observação | `catalogo`, `sacolinha`, `acessibilidade-navegacao` | Média |
| `sacolinha` | Model L521–L571; View L2619–L2651; Controller L2799–L2868 | Linhas do pedido, mesclagem, quantidades, total, FAB e estado vazio | `catalogo`, `pedido-whatsapp`, `acessibilidade-navegacao` | Média |
| `pedido-whatsapp` | Model L574–L594; Controller L2674–L2681, L2806–L2810 | Mensagem formatada e link `wa.me`; links fixos de contato | `sacolinha`, `identidade-contato` | Baixa |
| `identidade-contato` | HTML head/hero/footer; CSS L24–L252; `CONFIG` L406–L410 | Marca, localização, links, fontes, cores e créditos | — | Baixa |
| `acessibilidade-navegacao` | Controller L2724–L2741, L2920–L2937; CSS | Overlays, foco, teclado, ARIA, tema e movimento reduzido | `detalhe-item`, `sacolinha`, `busca-filtros` | Média |
| `empacotamento-publicacao` | `index.html`, `fonte/index.html`, `assets/`, `netlify.toml`, workflow | Artefato publicado, fonte, cache, deploy e extração de pacotes | Todos | Baixa |

🟢 **Entidades de domínio centrais:** 8 (ver `soul.md` e `data-dictionary.md`).
🟢 **Fluxogramas:** `flowcharts/catalogo.md`, `busca-filtros.md`, `detalhe-item.md`, `sacolinha.md`, `pedido-whatsapp.md`, `identidade-contato.md`, `acessibilidade-navegacao.md`, `empacotamento-publicacao.md`.

---

## 3. Análise por módulo

### 3.1 `catalogo`

**Funções e métodos principais**

| Nome | Local | Parâmetros | Retorno |
|---|---|---|---|
| `Money.format` | L413 | `cents: number` | `string` pt-BR |
| `Variant.constructor` | L424 | `{label, priceCents, allowsGin}` | instância |
| `MenuItem.constructor` | L434 | `data`, `context {categoryTitle, groupName, orderPrefix}` | instância |
| `MenuItem.unitPriceCents` | L453 | `variant`, `withGin` | int |
| `MenuItem.matches` | L457 | `normalizedQuery` | boolean |
| `MenuGroup.constructor` | L466 | `data`, `categoryTitle` | instância |
| `Category.constructor` | L477 | `data` | instância |
| `Category.itemCount` | L488 | — | int |
| `MenuCatalog.constructor` | L493 | `categories` | instância |
| `MenuCatalog.findItem` | L501 | `id` | `MenuItem\|null` |
| `MenuCatalog.filter` | L503 | `categoryId`, `rawQuery` | `{visible, visibleTotal, query}` |
| `MenuView.chipsHtml` | L2550 | `categories`, `totalItems` | HTML |
| `MenuView.priceHtml` | L2560 | `item` | HTML |
| `MenuView.itemHtml` | L2566 | `item`, `query` | HTML |
| `MenuView.groupHtml` | L2577 | `group`, `items`, `query` | HTML |
| `MenuView.categoryHtml` | L2589 | `category`, `groups`, `query` | HTML |
| `MenuView.menuHtml` | L2601 | `filterResult` | HTML |

**Algoritmos e lógica**
- 🟢 Formatação monetária: `(cents/100).toFixed(2)`, troca do ponto decimal por vírgula e inserção de separador de milhar com regex.
- 🟢 Preço unitário: preço da variante (ou do item, se não houver variante) + `CONFIG.ginExtraCents` quando `withGin` (L453–L456). A função **não valida** `allowsGin`; quem valida é `OrderSelection`.
- 🟢 Renderização do preço: item sem variantes → um preço; com variantes → um `<span>` por variante, cada um com `<small>label</small> preço` (L2560–L2565).
- 🟢 Renderização da lista: monta `<button class="item">` com thumb opcional, nome/descrição destacados pela busca, preço e seta (L2566–L2576).
- 🟢 Cabeçalho de categoria: imagem (sem posição), tag, título, subtítulo e, ao final, nota opcional com ícone (L2589–L2600).
- 🟢 Montagem do `itemsById` com `Map` na construção (L493–L499).

**Regras**
- 🟢 Item com variantes tem `priceCents: null`; item sem variantes tem preço próprio.
- 🟢 `orderName = orderPrefix + name`; prefixo do item sobrepõe o do grupo.
- 🟢 `offersGin` = alguma variante com `allowsGin`.
- 🟢 `metaLabel` = `categoryTitle` ou `categoryTitle · groupName`.
- 🟢 Busca de item usa nome + descrição + nome do grupo + título da categoria (sem variante/id).

**Tratamento de erros**
- 🟢 `findItem` retorna `null` para id inexistente; `openDetail` ignora o clique.
- 🟢 Não há validação de dados (ids duplicados, preços negativos etc.).

### 3.2 `busca-filtros`

**Funções e métodos principais**

| Nome | Local | Parâmetros | Retorno |
|---|---|---|---|
| `Text.normalize` | L619 | `s` | `string` |
| `MenuItem.matches` | L457 | `normalizedQuery` | boolean |
| `MenuCatalog.filter` | L503 | `categoryId`, `rawQuery` | `{visible, visibleTotal, query}` |
| `highlightHtml` | L2540 | `text`, `normalizedQuery` | HTML com `<mark>` |
| `renderChips` | L2684 | — | — |
| `markActiveChip` | L2687 | — | — |
| `renderMenu` | L2692 | — | — |
| `selectCategory` | L2706 | `categoryId` | — |
| `resetMenu` | L2715 | — | — |

**Algoritmos e lógica**
- 🟢 Normalização: `toLowerCase()` + `normalize("NFD")` + remoção do bloco Unicode `\u0300-\u036f`.
- 🟢 Filtro: percorre categorias (pula as que não são `"todos"` nem o id escolhido); em cada grupo filtra itens com `matches`; mantém apenas grupos com itens; soma `visibleTotal`; devolve `query` normalizada.
- 🟢 Destaque: localiza o primeiro índice do termo normalizado no texto normalizado e envolve o trecho original em `<mark>`, escapando as demais partes.
- 🟢 Contagem de resultados: singular/plural e texto entre aspas curvas, apenas quando há termo; botão de limpar conforme `uiState.query`.
- 🟢 Categoria + busca são cumulativas; chips não refletem filtro (contagem total da categoria).
- 🟢 Selecionar categoria rola até `#sec-<id>` (exceto `"todos"`).

**Casos de borda**
- 🟢 Query só com espaços: filtro usa `""` (não filtra), contagem não aparece, mas o botão de limpar aparece (pois `uiState.query` é truthy).
- 🟢 Id de categoria inválido: filtro devolve lista vazia e o estado vazio aparece.
- 🟡 O índice do destaque é calculado sobre a string normalizada; em geral o comprimento se mantém, mas caracteres combinantes fora da faixa removida poderiam desalinhar o recorte.
- 🟢 Termo de busca não inclui labels de variante: buscar "jarra" não encontra sucos.

### 3.3 `detalhe-item`

**Funções e métodos principais**

| Nome | Local | Parâmetros | Retorno |
|---|---|---|---|
| `OrderSelection.constructor` | L598 | `item` | instância |
| `OrderSelection.selectVariant` | L606 | `index` | — |
| `OrderSelection.setGin` | L610 | `on` | — |
| `OrderSelection.changeQuantity` | L611 | `delta` | — |
| `DetailView.variantsHtml` | L2609 | `item` | HTML |
| `fillDetail` | L2744 | `item` | — |
| `refreshSelection` | L2766 | — | — |
| `openDetail` | L2780 | `itemId`, `trigger` | — |
| `closeDetail` | L2790 | — | — |
| `addSelectionToCart` | L2841 | — | — |

**Algoritmos e lógica**
- 🟢 `OrderSelection` mantém o índice da variante (0), quantidade (1) e gin (`false`); `variant` é `null` para item sem variantes; `ginAllowed` depende da variante.
- 🟢 Troca de variante desliga gin se a nova variante não permitir; `setGin` também só aceita quando permitido.
- 🟢 Quantidade é limitada a 1..99; `refreshSelection` desabilita `−` em 1 e `+` em 99 e atualiza preço unitário, total e visibilidade do gin.
- 🟢 `fillDetail`: foto ou fallback textual com o nome; `metaLabel`; descrição oculta se vazia; variantes renderizadas se houver; linha de gin oculta se o item não oferecer gin.
- 🟢 `addSelectionToCart`: limpa a observação, adiciona ao carrinho, fecha o detalhe, atualiza o FAB e mostra toast "Adicionado ao pedido · Nx <orderName>".
- 🟢 `closeDetail` devolve o foco ao `detailTrigger`, se ainda existir.
- 🟢 O total exibido no botão é `unitCents × quantity`.

**Casos de borda**
- 🟢 O checkbox de gin fica desabilitado com dica quando o item oferece gin, mas a variante atual é sem álcool.
- 🟢 Item sem foto usa `#detailFallback`; item sem descrição esconde o parágrafo.
- 🟢 `openDetail` com id inexistente não faz nada.
- 🟢 `addSelectionToCart` sem `selection` retorna.
- 🟢 Observações do item são limitadas a 200 caracteres pelo HTML.

### 3.4 `sacolinha`

**Funções e métodos principais**

| Nome | Local | Parâmetros | Retorno |
|---|---|---|---|
| `CartLine.constructor` | L522 | `{id, item, variant, withGin, observation, quantity}` | instância |
| `CartLine.key` | L533 | — | string |
| `CartLine.subtotalCents` | L536 | — | int |
| `Cart.add` | L551 | `selection` | `CartLine` |
| `Cart.changeQuantity` | L563 | `id`, `delta` | — |
| `Cart.remove` | L569 | `id` | — |
| `Cart.clear` | L570 | — | — |
| `CartView.lineHtml` | L2620 | `line` | HTML |
| `CartView.linesHtml` | L2645 | `cart` | HTML |
| `CartView.fabLabel` | L2646 | `cart` | string |
| `refreshCartFab` | L2799 | — | — |
| `renderCart` | L2811 | — | — |
| `openCart` / `closeCart` | L2819 / L2823 | — | — |
| `handleCartAction` | L2856 | `action`, `lineId` | — |

**Algoritmos e lógica**
- 🟢 Mesclagem por chave `itemId|variantLabel|withGin|observation`: se existir linha com a mesma chave, soma quantidades (limitando a 99); senão, cria nova linha com `nextLineId` e incrementa o contador.
- 🟢 Quantidade: `changeQuantity` soma `delta`, limita a 99 e remove a linha se ≤ 0.
- 🟢 Agregações: `count` = soma das quantidades; `totalCents` = soma dos subtotais; `isEmpty` = nenhuma linha.
- 🟢 Linhas são renderizadas com thumb (ou inicial do nome como fallback), nome, metadados (`extrasLabel` + preço unitário "cada"), observação, controles de quantidade, remover e subtotal.
- 🟢 FAB oculto quando vazio; visível com label e `aria-label` "Ver pedido · N item(ns) · R$ total".
- 🟢 Foco após ação de linha: mesmo botão de ação (se ainda habilitado), senão "−", senão Voltar.
- 🟢 "Limpar" esvazia linhas e a observação geral, re-renderiza, atualiza o FAB e foca o botão Voltar.

**Casos de borda**
- 🟢 `clear()` não reinicia `nextLineId` (inofensivo para a UI, mas o contador absoluto cresce).
- 🟢 `Cart.add` recebe `quantity` da seleção; a UI já limita a 1..99; a mesclagem também limita a 99.
- 🟡 A chave usa `|` como separador; caso um label ou observação contivesse o separador, poderia haver colisão. Os labels atuais não contêm `|`.
- 🟢 Sem persistência: recarregar a página esvazia a sacolinha.
- 🟢 O carrinho guarda nomes, preços e fotos como snapshot no momento da inclusão.

### 3.5 `pedido-whatsapp`

**Funções e métodos principais**

| Nome | Local | Parâmetros | Retorno |
|---|---|---|---|
| `WhatsAppMessage.format` | L575 | `cart`, `generalObservation` | string |
| `WhatsAppMessage.orderUrl` | L590 | `cart`, `generalObservation` | string URL |
| `applyWhatsappLinks` | L2674 | — | — |
| `refreshCartOrderLink` | L2806 | — | — |
| `Text.cleanObservation` | L622 | `s` | string |

**Algoritmos e lógica**
- 🟢 Formata cada linha: `quantidade + "x " + orderName`, extras entre parênteses (`variantLabel`, `com gin`), travessão + subtotal formatado; se houver observação, acrescenta linha `Obs: ...`.
- 🟢 Cabeçalho fixo `"Olá! Quero pedir pelo cardápio online:"`, linhas unidas por `\n`, total e observação geral opcional.
- 🟢 URL: `CONFIG.whatsappUrl + "?text=" + encodeURIComponent(mensagem)`.
- 🟢 `applyWhatsappLinks` define `href` de `[data-whatsapp-link]` (hero e rodapé, sem texto) e ajusta preço/ARIA do gin.
- 🟢 `refreshCartOrderLink` atualiza totais exibidos, `#cartOrderBtn.href` e o link ao digitar observação geral.

**Regras e limites**
- 🟢 Sem backend/checkout/pagamento/status; o pedido é o texto enviado ao app WhatsApp.
- 🟢 Não há limite de tamanho total no JS; apenas `maxlength="200"` nos textareas.
- 🟢 O número do WhatsApp fica em um único ponto (`CONFIG`).
- 🟢 Teste de referência do README (R$ 169,00) é consistente com os preços em centavos.

### 3.6 `identidade-contato`

- 🟢 HTML semântico de hero (badge, h1, localização, subtítulo, CTAs) e rodapé (nome, endereço resumido, links, versículo, crédito).
- 🟢 Cores em tokens CSS; tema escuro automático por `prefers-color-scheme`; fontes Google (`Baloo 2`, `Nunito Sans`) com fallback `system-ui, sans-serif`.
- 🟢 WhatsApp centralizado em `CONFIG`; Instagram duplicado em dois links fixos; OG/URL do Netlify e favicon embutidos só no `index.html` raiz.
- 🟢 Não exibe horário, telefone fixo, endereço completo, avaliações, nomes de proprietários ou biografia.
- 🟡 Preferência de não incluir biografia/nomes vem de `docs/informacoes-coletadas.md`; a ausência no HTML é confirmada.

### 3.7 `acessibilidade-navegacao`

- 🟢 Overlays: `hidden` + classe `open` + animação; `body.detail-open` bloqueia scroll; fundo inerte via `inert` (quando suportado).
- 🟢 Foco: vai para o botão Voltar ao abrir; retorna ao item de origem (detalhe) ou ao FAB (sacolinha); `Escape` fecha; `Tab`/`Shift+Tab` circulam dentro do overlay.
- 🟢 ARIA: `role="dialog"`, `aria-modal`, `aria-labelledby`, `aria-pressed` dos chips, `aria-label` dos botões, `role="status"`/`aria-live` para contagem, toast e quantidade, `role="radiogroup"` das variantes.
- 🟢 `prefers-reduced-motion` desliga transições, animações e scroll suave; `:focus-visible` desenha contorno nos controles.
- 🟢 Toast temporário (2600 ms) com timer reiniciável.
- 🟡 Não há evidência de testes com leitor de tela ou auditoria de acessibilidade.

### 3.8 `empacotamento-publicacao`

- 🟢 Dois HTMLs equivalentes: `index.html` raiz (publicado) e `fonte/index.html` (autoria). CSS, JS e dados idênticos; imagens em base64 na raiz (134 `data:image/`) e referências a `assets/` no fonte (133, todas existentes).
- 🟢 `netlify.toml`: `publish = "."`, `command = ""`; cache de 7 dias para `/assets/*` e revalidação para `/index.html`.
- 🟢 Workflow `.github/workflows/extrair-pacotes.yml`: dispara em push de `pacotes/**`, descompacta zips na raiz, apaga `pacotes/`, commita e faz push (permissão `contents: write`, `actions/checkout@v4`).
- 🟢 Git: 9 commits; `4062d0d` trouxe o `index.html` já autocontido; `865a60e` trouxe `assets/`, `fonte/`, `fotos-originais/`, `docs/`.
- 🟢 **Q1:** processo atual externo (IA/Muse) + envio via navegador, sem script versionado; a reimplementação deve ter build reproduzível.
- 🟡 `publish = "."` tende a expor também `fonte/`, `fotos-originais/` e `docs/` na hospedagem — validar se é intencional.

---

## 4. Algoritmos transversais

### 4.1 Formatação de dinheiro (`Money.format`, L413)
🟢 Recebe centavos (inteiro), divide por 100, fixa 2 casas, troca `.` por `,` e agrupa milhares com `.`. Devolve prefixo `R$ `.

### 4.2 Normalização de texto (`Text.normalize`, L619)
🟢 Minúsculas + decomposição NFD + remoção de marcas combinantes. Usada na busca e no destaque.

### 4.3 Escapamento e destaque (`escapeHtml`, `highlightHtml`, L2535–L2547)
🟢 `escapeHtml` cobre `& < > " '`. `highlightHtml` escapa todo o texto e marca a primeira ocorrência do termo normalizado. URLs de categoria e banner não passam por `escapeHtml` (dados controlados).

### 4.4 Chave de mesclagem da sacolinha (`CartLine.key`, L533–L535)
🟢 `[itemId, variantLabel, withGin ? "gin" : "", observation].join("|")`.

### 4.5 Mensagem de WhatsApp (`WhatsAppMessage`, L574–L593)
🟢 Formatação determinística a partir do carrinho e da observação geral; o link é montado com `encodeURIComponent`. Não há chamada de rede.

### 4.6 Gestão de foco e overlays (`openOverlay`/`closeOverlay`, L2728–L2741; teclado, L2920–L2937)
🟢 Um único overlay ativo por vez na UI; o fundo é inerte; a armadilha de foco considera apenas controles focáveis visíveis do overlay.

## 5. Tratamento de erros e casos de borda

- 🟢 Não há `try`/`catch` no código; não há chamadas de rede para falhar.
- 🟢 O bootstrap assume que todos os 41 ids do mapa `els` existem no HTML; se algum faltar, um erro de `null` interrompe o script.
- 🟢 `findItem` e guardas de `selection` evitam acesso a item inexistente em `openDetail`/`refreshSelection`/`addSelectionToCart`.
- 🟢 `e.target.closest` é usado com guarda (`e.target.closest ? ... : null`) na delegação.
- 🟢 `openDetail`/`closeDetail` não usam `history`/hash: o botão Voltar do navegador não fecha overlay nem preserva estado (🟡 inferido pela ausência de `hashchange`/`pushState`).
- 🟢 Item sem foto: lista sem thumb, detalhe com fallback, sacolinha com inicial do nome.
- 🟢 Item sem descrição: detalhe oculta o parágrafo; lista mostra só o nome.
- 🟢 Busca com espaços, categoria inválida, id inexistente, carrinho vazio e limites de quantidade têm tratamento conforme descrito.
- 🟢 Quantidade máxima de 99 e `maxlength="200"` nas observações.
- 🟢 Nenhuma persistência (recarregar perde carrinho, busca e seleção).
- 🟢 `inert` tem fallback (só é definido se `"inert" in el`); CSS moderno (`:has`, `color-mix`, `svh`) não tem fallback (🟡 risco em navegadores antigos).
- 🟢 Sem sanitização de dados na origem; o HTML é confiável porque o catálogo é estático e controlado.
- 🟢 O `index.html` raiz tem 6,1 MB por causa das imagens base64 no HTML; o download inicial inclui todo o catálogo e as imagens (🟡 impacto de performance), embora os `<img>` usem `loading="lazy"`.

## 6. Metadados e configurações

| Item | Onde | Observação | Confiança |
|---|---|---|---|
| `CONFIG` (WhatsApp, gin, maxQuantity) | L406–L410 | constante única e congelada | 🟢 |
| `MENU_DATA` | L627–L2526 | dados literais; 124 itens | 🟢 |
| Ids de DOM esperados | L2657–L2666 | 41 ids | 🟢 |
| Estado de UI `uiState` | L2668 | categoria + query | 🟢 |
| Tokens de cor e tema | L25–L32 | claro/escuro | 🟢 |
| Fontes Google | L21–L23 | externas | 🟢 |
| Metadados OG/Twitter | L11–L20 (só raiz) | URL Netlify fixa na imagem/URL | 🟢 |
| Favicon | L7–L8 | base64 na raiz; `assets/favicon.png` no fonte | 🟢 |
| `netlify.toml` | o arquivo | publish/cache | 🟢 |
| Workflow | `.github/workflows/extrair-pacotes.yml` | unzip de `pacotes/` e commit | 🟢 |
| Flag de feature / ambiente | — | não há | 🟢 |

## 7. Riscos técnicos e lacunas

| Item | Confiança | Descrição |
|---|---|---|
| Build não versionado | 🟡 (Q1) | Processo atual externo (IA/Muse), sem script; a reimplementação deve gerar a raiz por build reproduzível. |
| Duplicação de código | 🟢 | Raiz e `fonte/` precisam ser sincronizados à mão; CSS/JS/dados são idênticos hoje. |
| Tamanho do HTML | 🟢 | 6,1 MB de HTML com 134 imagens base64; todo o catálogo e mídia viajam no primeiro carregamento. |
| Exposição de pastas | 🟡 | `publish = "."` pode publicar `fonte/`, `fotos-originais/`, `docs/` e `README.md` como conteúdo estático. |
| Fluxo `pacotes/` | 🟢 (Q3) | Usado uma única vez na carga inicial; documentar como carga eventual ou remover na reimplementação. |
| Persistência/carrinho | 🟡 | Recarregar a página esvazia o pedido; desejo de negócio não confirmado. |
| Fonte autoritativa | 🟢 (Q2) | Transcrição do cardápio físico (2026-12-12); atualização manual pelo desenvolvedor; preços a conferir item a item. |
| Tests | 🟢 | Nenhum teste automatizado; apenas caso de referência manual no README. |
| Validação de dados | 🟢 | Sem validação em runtime de ids, preços e consistência. |
| Duplicação do Instagram | 🟢 | Dois links fixos, fora de `CONFIG`. |
| Acessibilidade não auditada | 🟡 | Boas práticas presentes, sem teste com leitores de tela. |
| Compatibilidade de CSS moderno | 🟡 | Uso de `:has`, `color-mix`, `svh`, `min()/clamp()` sem fallback explícito. |
| Segurança de imagem em template | 🟢 | URLs de `category.img` e `banner.src` entram sem escape (dados estáticos controlados). |

## 8. Cobertura e confiança da análise

- 🟢 CSS completo (L24–L252), HTML do corpo (L254–L390) e JavaScript completo (L392–L2944) foram lidos.
- 🟢 `MENU_DATA` foi analisado programaticamente: contagens, schemas, ids, variantes, preços, prefixos, gin e descrições.
- 🟢 Os 8 módulos do plano foram analisados; todos têm fluxograma em `flowcharts/`.
- 🟢 O dicionário de dados cobre dados literais, classes de domínio e estado de UI.
- 🟢 Não há execução da aplicação nem teste automatizado nesta análise; o responsável por testes/execução é o usuário/Visor (agente independente).
