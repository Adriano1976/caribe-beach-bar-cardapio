# Inventário do Projeto — caribe-beach-bar-cardapio

> Gerado pelo **Scout** (Reversa 1.3.7) em 2026-12-17
> Nível de documentação: **Completo** · Idioma: Português
>
> **Escala de confiança**
> 🟢 CONFIRMADO — extraído diretamente do código
> 🟡 INFERIDO — baseado em padrões, pode estar errado
> 🔴 LACUNA — requer validação humana

---

## 1. Visão geral

🟢 Site estático de **cardápio digital** do **Caribe Beach Bar** (quiosque de praia na orla da Aruana, Aracaju/SE). É uma aplicação de **página única** em HTML, CSS e JavaScript **inline**, sem servidor, sem banco de dados e sem etapa de build: o cliente navega pelo catálogo (6 categorias, 13 grupos, **124 itens**, 44 variantes e 124 fotos), busca/filtra, vê o detalhe do item, monta uma "sacolinha" e envia o pedido completo numa única mensagem para o WhatsApp da casa.

🟢 O repositório contém **dois HTMLs funcionalmente equivalentes**:

| Arquivo | Tamanho | Papel |
|---|---|---|
| `index.html` (raiz) | 6,1 MB | Artefato publicado: CSS/JS/dados + **todas as imagens embutidas em base64** + metadados Open Graph + favicon embutido |
| `fonte/index.html` | 117 KB | Fonte de autoria: mesmo CSS, JS e dados; imagens e favicon referenciados por caminho em `assets/` |

🟢 A comparação normalizada (ignorando os `src` de imagem e as 10 linhas de Open Graph presentes só na raiz) mostra CSS, JavaScript e documento **idênticos** entre os dois arquivos. 🟢 Os dados do cardápio (`MENU_DATA`) também são idênticos nos dois.

---

## 2. Estrutura de pastas

```
caribe-beach-bar-cardapio/
├── index.html                    # artefato publicado (single-file, imagens base64)
├── fonte/
│   ├── index.html                # fonte de autoria (imagens via assets/)
│   └── icon.webp                 # imagem não referenciada
├── assets/                       # 133 imagens, todas referenciadas pelo fonte
├── fotos-originais/              # 58 arquivos de origem, não referenciados pelo app
│   ├── drive-fotos/              # 48 fotos (.jpg)
│   ├── fotos-itens/              # 8 fotos (.jpg)
│   └── testes-fundo/             # 2 .json + 1 .png + 1 .webp
├── docs/
│   └── informacoes-coletadas.md  # pesquisa de dados do estabelecimento
├── .github/workflows/
│   └── extrair-pacotes.yml       # CI: descompacta pacotes/ enviados por push
├── netlify.toml                  # configuração de publicação estática
├── README.md                     # visão geral e instruções de manutenção
├── .gitignore
├── favicon-logo.png              # artefato de marca (não referenciado por HTML)
├── og-cover.jpg                  # imagem Open Graph (referenciada via URL no index raiz)
├── AGENTS.md                     # instruções do framework Reversa (ferramenta)
├── .agents/                      # skills do Reversa (ferramenta)
└── .reversa/                     # estado e configuração do Reversa (ferramenta)
```

🟢 **Contagem** (excluindo `.git`, `.agents`, `.reversa`, `node_modules`, `dist`, `build`, `coverage`, `__pycache__`, `.cache`): **202 arquivos**, sendo 201 do projeto e `AGENTS.md` do framework Reversa.

---

## 3. Linguagens e volumes

| Linguagem | Extensão | Arquivos | Volume | Observação |
|---|---|---|---|---|
| HTML | `.html` | 2 | 2.946 e 2.936 linhas | Raiz e `fonte/` |
| JavaScript | inline (`<script>`) | 2 | 2.551 linhas por arquivo | ES moderno (`class`, `const`, arrow functions); sem módulos ES |
| CSS | inline (`<style>`) | 2 | 227 linhas por arquivo | Variáveis CSS, `prefers-color-scheme`, `prefers-reduced-motion` |
| Markdown | `.md` | 3 | — | `README.md`, `docs/informacoes-coletadas.md`, `AGENTS.md` |
| JSON | `.json` | 2 | — | Metadados em `fotos-originais/testes-fundo/` |
| YAML | `.yml` | 1 | — | Workflow do GitHub Actions |
| TOML | `.toml` | 1 | — | `netlify.toml` |
| Imagens | `.webp` / `.jpg` / `.jpeg` / `.png` | 187 | — | 129 webp, 59 jpg, 1 jpeg, 3 png |

🟢 **Linguagem principal:** HTML com JavaScript e CSS embutidos (não há arquivos `.js` ou `.css` separados).

🟢 O `index.html` da raiz tem 6,1 MB por causa das imagens em base64 (134 ocorrências de `data:image/`); o código em si não é maior que o do fonte.

---

## 4. Tecnologias e frameworks

🟢 **Stack:** HTML5 + CSS3 + JavaScript puro (vanilla), sem framework, sem bundler, sem gerenciador de pacotes.

| Item | Situação | Evidência |
|---|---|---|
| Frameworks JS | Nenhum | `index.html`, `fonte/index.html` |
| Gerenciador de pacotes | Nenhum | ausência de `package.json`, lockfiles |
| Build/transpilação | Nenhum (`command = ""`) | `netlify.toml`; ausência de scripts de build |
| Fontes | **Google Fonts** (CDN externo): `Baloo 2` (600, 700, 800) e `Nunito Sans` (400, 600, 700, 800, opsz 6..12) | `<link href="https://fonts.googleapis.com/css2?...">` |
| Integrações externas | WhatsApp (`wa.me`), Instagram, Netlify, GitHub Actions | `CONFIG.whatsappUrl`, links no hero/rodapé, `netlify.toml`, workflow |
| APIs de navegador | DOM, `inert`, `requestAnimationFrame`, `setTimeout`, `scrollIntoView`, `history`? não; `localStorage`? não | controller `index.html` L2657–L2944 |

🟢 **Nenhum uso de** `localStorage`, `sessionStorage`, `indexedDB`, `fetch`, `XMLHttpRequest` ou service worker. O estado da sacolinha existe apenas em memória (perde-se ao recarregar a página).

🟢 **Arquitetura interna** declarada no próprio código: camadas **MODEL** (L404–L623), **VIEW** (L2531–L2651) e **CONTROLLER** (L2653–L2944), com delegação de eventos e re-renderização do HTML. Classes de modelo: `Money`, `Variant`, `MenuItem`, `MenuGroup`, `Category`, `MenuCatalog`, `CartLine`, `Cart`, `WhatsAppMessage`, `OrderSelection`, `Text`. Views: `MenuView`, `DetailView`, `CartView`.

---

## 5. Pontos de entrada

| Caminho | Tipo | Observação |
|---|---|---|
| `index.html` | `app_entry` / artefato publicado | Carregado diretamente pela Netlify (publish = raiz). Autossuficiente em imagens. |
| `fonte/index.html` | fonte de autoria | Mesma aplicação, porém com `src` apontando para `assets/`; usável localmente se aberto a partir da raiz do repositório. |

🟢 **Bootstrap da aplicação** (final do `<script>`, L2940–L2943): `applyWhatsappLinks(); renderChips(); renderMenu(); refreshCartFab();`.

🟢 **Fluxo principal:** hero/rodapé → busca e chips → lista por categoria/grupo → clique no item → detalhe (variante, gin, quantidade, observação) → "Adicionar ao pedido" → FAB "Ver pedido" → sacolinha → "Pedir no WhatsApp" (link com `text=`).

---

## 6. Configuração, CI/CD e publicação

🟢 **`netlify.toml`**
- `publish = "."`, `command = ""` (publica a raiz sem build).
- Cache: `/assets/*` com `max-age=604800` (7 dias); `/index.html` com `max-age=0, must-revalidate`.

🟢 **`.github/workflows/extrair-pacotes.yml`**
- Dispara em `push` com alterações em `pacotes/**`.
- Faz checkout, descompacta `pacotes/*.zip` na raiz, remove `pacotes/` e commita o resultado (mensagem "Salva todas as pastas do projeto (assets, fonte, fotos-originais, docs)").
- Permissão `contents: write`; usa `actions/checkout@v4`.

🟡 O fluxo sugere que `assets/`, `fonte/`, `fotos-originais/` e `docs/` entraram no repositório via zip enviado à pasta `pacotes/`, que é removida em seguida. Não há `pacotes/` no estado atual.

🟢 **`.gitignore`:** cobre `.env*`, chaves/certificados, `credentials*`, `*secret*`, `*token*`, `.netlify/`, artefatos de SO/editores, `node_modules/`, `dist/`, `build/`, `.cache/`, `*.log`, `*.tmp`, `*.bak`.

🟢 **Git:** branch `main`; histórico com 9 commits desde o commit inicial (a arqueologia detalhada fica com o Detetive).

🟢 **Docker:** ausente. **`.env`/config de segredos:** ausente.

🟢 **URL de produção referenciada** nos metadados Open Graph do `index.html` da raiz: `https://caribe-beach-bar-cardapio.netlify.app/`.

---

## 7. Banco de dados

🟢 **Nenhum banco de dados, DDL, migrations, ORM ou schema externo.**

🟢 Os dados do cardápio são um array JavaScript literal (`const MENU_DATA = [...]`, L627–L2526) em formato JSON, com preços em centavos, ids estáveis e fotos embutidas (no artefato raiz) ou referenciadas (no fonte). A sacolinha é apenas em memória (`class Cart`).

---

## 8. Cobertura de testes

🟢 **Nenhum framework de teste e nenhum arquivo de teste** (`*.test.*` / `*.spec.*` / `__tests__`).

🟡 O `README.md` traz um **teste de referência manual**: Moqueca de Peixe (R$ 140,00) + jarra de suco de acerola (R$ 15,00) + 2 Sprite Lata (R$ 14,00) = **R$ 169,00**, numa única mensagem de WhatsApp. É um caso de aceitação documentado, não automatizado.

---

## 9. Módulos identificados

> O Scout identifica **8 áreas funcionais** (não há módulos/pastas de código). Elas são a base sugerida para a Fase 2 (Arqueólogo) e para a organização das specs.

| # | Módulo (feature) | Responsabilidade | Evidências 🟢 |
|---|---|---|---|
| 1 | `catalogo` | Modelo dos dados do cardápio (categorias, grupos, itens, variantes, preços em centavos), dinheiro e renderização da lista/notas | `class Money` L413; `Variant` L423; `MenuItem` L433; `MenuGroup` L465; `Category` L476; `MenuCatalog` L492; `MENU_DATA` L627–L2526; `MenuView` L2549; `renderMenu` L2692 |
| 2 | `busca-filtros` | Busca sem acento, filtro por categoria, chips com contagem, destaque do termo, estado vazio | `Text.normalize` L618; `MenuItem.matches` L457; `MenuCatalog.filter` L503; `highlightHtml` L2540; `renderChips` L2684; `selectCategory` L2706; `resetMenu` L2715 |
| 3 | `detalhe-item` | Tela de detalhe, variantes (ex.: copo/jarra), acréscimo de gin, quantidade (1–99), observação, total do item | `OrderSelection` L597; `DetailView` L2608; `fillDetail` L2744; `refreshSelection` L2766; `openDetail` L2780; `addSelectionToCart` L2841 |
| 4 | `sacolinha` | Carrinho com linhas mescladas por item+variante+gin+observação, quantidade, remoção, limpar, total, FAB e toast | `CartLine` L521; `Cart` L546; `CartView` L2619; `refreshCartFab` L2799; `renderCart` L2811; `openCart` L2819; `handleCartAction` L2856 |
| 5 | `pedido-whatsapp` | Formatação da mensagem (itens, extras, observações, total) e URL `wa.me` com `text`; links fixos de WhatsApp | `WhatsAppMessage` L574; `CONFIG.whatsappUrl` L407; `applyWhatsappLinks` L2674; `refreshCartOrderLink` L2806 |
| 6 | `identidade-contato` | Identidade da casa no hero/rodapé, localização, Instagram, slogan, versículo, avisos e telefone | HTML do hero L256–L269; footer L291–L302; `CONFIG` L406–L410 |
| 7 | `acessibilidade-navegacao` | Diálogos em tela cheia, fundo inerte, foco que retorna à origem, foco preso em overlay, `Esc`, `aria-*`, toast, tema claro/escuro por preferência, redução de movimento | `setBackgroundInert` L2724; `openOverlay`/`closeOverlay` L2728–L2741; listener de teclado L2920–L2937; CSS `prefers-color-scheme` L30–L32 e `prefers-reduced-motion` L251; `role="dialog"` L309 e L361 |
| 8 | `empacotamento-publicacao` | Artefato único publicado (imagens base64 + favicon embutido + Open Graph), fonte de autoria, config Netlify e workflow GitHub | `index.html` raiz; `fonte/index.html`; `netlify.toml`; `.github/workflows/extrair-pacotes.yml`; `og-cover.jpg` |

🟢 **Dependências entre módulos:** `detalhe-item` e `sacolinha` dependem de `catalogo` (item, variante e preço); `sacolinha` e `pedido-whatsapp` dependem de `Cart`; `busca-filtros` consulta `MenuCatalog`; `acessibilidade-navegacao` atravessa `detalhe-item`, `sacolinha` e `busca-filtros`; `empacotamento-publicacao` reproduz os demais.

---

## 10. Catálogo de dados (resumo)

| Categoria (id) | Rótulo | Grupos | Itens | Observação 🟢 |
|---|---|---|---|---|
| `sucos` | Sucos | 2 | 10 | — |
| `almoco` | Almoço | 1 | 13 | Nota: almoços servem de duas a três pessoas |
| `petiscos` | Petiscos | 1 | 24 | — |
| `drinks` | Coquetéis & Drinks | 2 | 9 | Nota: drink com gin, acréscimo de R$ 5,00 |
| `bebidas` | Bebidas | 4 | 48 | — |
| `caldinho` | Caldinho, Pastéis & Porções | 3 | 20 | Possui grupo com banner |

🟢 **Totais:** 6 categorias · 13 grupos · **124 itens** · 44 variantes · 124 fotos · 1 banner de grupo.
🟢 Itens com variantes têm `priceCents: null` e preço em `variants[]`; a propriedade `allowsGin` (por variante) controla a oferta de gin. O acréscimo de gin é `CONFIG.ginExtraCents = 500` (R$ 5,00); quantidade máxima `CONFIG.maxQuantity = 99`.

---

## 11. Ativos (assets)

🟢 `assets/`: **133 arquivos** — 127 `.webp`, 4 `.jpg`, 1 `.jpeg`, 1 `.png` (favicon). Todos os 133 são referenciados pelo `fonte/index.html`; **nenhum arquivo faltante e nenhum asset não utilizado** (cruzamento automático de referências).

🟢 `fotos-originais/`: **58 arquivos** (54 `.jpg`, 2 `.json`, 1 `.webp`, 1 `.png`) — material de origem (fotos do Drive, fotos de itens, testes de fundo e metadados de geração). **Não** referenciado pelo app.

🟢 Outros ativos: `favicon-logo.png` (raiz, não referenciado por HTML), `og-cover.jpg` (usado via URL no Open Graph do `index.html` raiz), `fonte/icon.webp` (não referenciado).

🟢 No artefato raiz, todos os 133 arquivos de imagem referenciados pelo fonte aparecem embutidos (o favicon é duplicado em `icon` e `apple-touch-icon`, totalizando 134 data URIs).

---

## 12. Lacunas e riscos observados

| Item | Confiança | Descrição |
|---|---|---|
| Geração do `index.html` raiz | 🟡 (Q1) | O processo atual é externo (assistido por IA/Muse), a partir de `fonte/index.html` + `assets/`, com envio via navegador; não há script versionado. A reimplementação deve criar build reproduzível. |
| Duas cópias do código | 🟢 CONFIRMADO | `index.html` e `fonte/index.html` contêm o mesmo CSS/JS/dados; qualquer alteração precisa ser replicada manualmente nos dois arquivos, com risco de divergência. |
| Origem da pasta `pacotes/` | 🟡 INFERIDO | O workflow espera zips em `pacotes/`, que não existe hoje; não há registro no repositório de quem os envia. |
| Persistência da sacolinha | 🟢 CONFIRMADO | O carrinho é só em memória; recarregar a página esvazia o pedido. Comportamento atual, não necessariamente um defeito. |
| Dados de negócio hardcoded | 🟢 CONFIRMADO | Itens, preços, notas e contatos vivem em `MENU_DATA`/`CONFIG`/HTML; não há CMS, banco ou painel administrativo. |
| Testes automatizados | 🟢 CONFIRMADO | Nenhum; existe apenas caso de referência manual no README. |
| Dependência externa de fontes | 🟢 CONFIRMADO | O visual depende do Google Fonts; o CSS prevê fallback `system-ui, sans-serif`. |
| Fontes/extensão de imagem | 🟢 CONFIRMADO | Uso extensivo de `.webp`, `.jpg`, `.jpeg` e `.png`; o favicon embutido no artefato raiz é PNG base64. |

---

## 13. Sugestão de organização das specs (Scout)

- **Granularidade sugerida:** `feature` (fallback — não há sinal dominante de outra heurística)
- **Por quê:** é uma aplicação de página única, sem roteamento, sem pastas de domínio e sem specs BDD; a divisão natural é pelas funcionalidades do cardápio.
- **Sinais:** nenhum sinal claro de organização estrutural (`index.html`, `fonte/index.html`); a organização é inferida do código (classes MVC e áreas funcionais).
- **Features propostas:** `catalogo`, `busca-filtros`, `detalhe-item`, `sacolinha`, `pedido-whatsapp`, `identidade-contato`, `acessibilidade-navegacao`, `empacotamento-publicacao`.

Essa sugestão é pré-selecionada no menu de organização das specs; a decisão final é do usuário.
