# Code/Spec Matrix — caribe-beach-bar-cardapio

> Gerado pelo **Redator** (Reversa 1.3.7) em 2026-12-17
> Escopo: arquivos do legado ↔ units de especificação geradas em `_reversa_sdd/`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA · n/a sem unit correspondente

## 1. Resumo de cobertura

- 🟢 **8 units** geradas: `catalogo`, `busca-filtros`, `detalhe-item`, `sacolinha`, `pedido-whatsapp`, `identidade-contato`, `acessibilidade-navegacao`, `empacotamento-publicacao`.
- 🟢 **24 arquivos canônicos** (3 por unit) + **1 opcional** (`pedido-whatsapp/contracts.md`) + **3 globais** (`user-stories/consulta-ao-cardapio.md`, `user-stories/pedido-pelo-whatsapp.md`, `traceability/code-spec-matrix.md`) = **28 arquivos**.
- 🟢 **Cobertura de arquivos do legado:** **141 de 201 (≈70,1%)** mapeados a alguma unit.
  - Cobertos: `index.html` raiz, `fonte/index.html`, 133 arquivos de `assets/`, `netlify.toml`, `.gitignore`, `.github/workflows/extrair-pacotes.yml`, `README.md`, `favicon-logo.png`, `og-cover.jpg`.
  - Sem unit (n/a): 58 arquivos de `fotos-originais/` (material de origem), `docs/informacoes-coletadas.md` (pesquisa/contexto), `fonte/icon.webp` (não referenciado).
- 🟢 Fora da contagem do legado: `AGENTS.md`, `.agents/` e `.reversa/` (ferramenta Reversa).

## 2. Matriz por trecho de código — `index.html` (raiz)

> Em `fonte/index.html`, subtraia 10 das linhas.

| Arquivo do legado | Trecho (linhas) | Unit correspondente | Cobertura |
|---|---|---|---|
| `index.html` | 1–23 (`<head>`, fontes, título/descrição, favicon, OG) | `identidade-contato`, `empacotamento-publicacao` | 🟢 |
| `index.html` | 24–252 (CSS: tokens, tema, layout, foco, reduced-motion) | `identidade-contato`, `acessibilidade-navegacao` | 🟢 |
| `index.html` | 254–302 (hero, toolbar, rodapé) | `identidade-contato` | 🟢 |
| `index.html` | 304–390 (FAB, diálogo `#detail`, diálogo `#cart`, toast) | `detalhe-item`, `sacolinha`, `pedido-whatsapp`, `acessibilidade-navegacao` | 🟢 |
| `index.html` | 392–400 (comentário de arquitetura MVC) | documentação transversal (`code-analysis.md`/`architecture.md`) | 🟢 |
| `index.html` | 402–623 (MODEL: `CONFIG`, `Money`, `Variant`, `MenuItem`, `MenuGroup`, `Category`, `MenuCatalog`, `CartLine`, `Cart`, `WhatsAppMessage`, `OrderSelection`, `Text`) | `catalogo`, `detalhe-item`, `sacolinha`, `pedido-whatsapp`, `identidade-contato` | 🟢 |
| `index.html` | 627–2526 (`MENU_DATA`: 6 categorias, 13 grupos, 124 itens, 44 variantes) | `catalogo` | 🟢 |
| `index.html` | 2528–2529 (instâncias `catalog` e `cart`) | `catalogo`, `sacolinha` | 🟢 |
| `index.html` | 2531–2606 (VIEW: `escapeHtml`, `highlightHtml`, `MenuView`) | `catalogo`, `busca-filtros` | 🟢 |
| `index.html` | 2608–2617 (`DetailView`) | `detalhe-item` | 🟢 |
| `index.html` | 2619–2651 (`CartView`) | `sacolinha` | 🟢 |
| `index.html` | 2653–2666 (`els`: 41 ids) | transversal (controllers) | 🟢 |
| `index.html` | 2668–2721 (`uiState`, chips, busca, `renderMenu`, `selectCategory`, `resetMenu`) | `busca-filtros` | 🟢 |
| `index.html` | 2724–2741 (overlays: inert, foco, scroll) | `acessibilidade-navegacao`, `detalhe-item`, `sacolinha` | 🟢 |
| `index.html` | 2744–2796 (detalhe: fill, refresh, open/close) | `detalhe-item`, `acessibilidade-navegacao` | 🟢 |
| `index.html` | 2799–2868 (sacolinha: FAB, link, render, ações, toast) | `sacolinha`, `pedido-whatsapp`, `acessibilidade-navegacao` | 🟢 |
| `index.html` | 2871–2918 (listeners: chips, menu, busca, detalhe, sacolinha, observação) | `busca-filtros`, `detalhe-item`, `sacolinha`, `pedido-whatsapp` | 🟢 |
| `index.html` | 2920–2937 (`keydown`: Esc e armadilha de foco) | `acessibilidade-navegacao` | 🟢 |
| `index.html` | 2940–2943 (bootstrap) | todas as units (transversal) | 🟢 |

## 3. Matriz por arquivo/pasta do legado

| Arquivo/pasta do legado | Unit(s) correspondente(s) | Cobertura | Observação |
|---|---|---|---|
| `index.html` | Todas as 8 units | 🟢 | Artefato publicado; ver matriz por trecho acima |
| `fonte/index.html` | Todas as 8 units | 🟢 | Fonte de autoria; CSS/JS/dados idênticos à raiz; OG ausente |
| `assets/` (133 arquivos) | `catalogo` (fotos/itens), `identidade-contato` (hero/favicon), `empacotamento-publicacao` (fonte) | 🟢 | Agregado por pasta: 127 webp, 4 jpg, 1 jpeg, 1 png; todos referenciados pelo fonte |
| `netlify.toml` | `empacotamento-publicacao` | 🟢 | Publicação/cache |
| `.github/workflows/extrair-pacotes.yml` | `empacotamento-publicacao` | 🟢 | Importação via zips/auto-commit |
| `.gitignore` | `empacotamento-publicacao` | 🟢 | Proteção de segredos/locais |
| `README.md` | `empacotamento-publicacao`, `catalogo`, `identidade-contato` (contexto) | 🟢 | Instruções e caso de referência; contém inconsistências (BR-44/BR-45) |
| `favicon-logo.png` | `identidade-contato`, `empacotamento-publicacao` | 🟢 | Artefato de marca; não referenciado por HTML |
| `og-cover.jpg` | `identidade-contato`, `empacotamento-publicacao` | 🟢 | Imagem Open Graph referenciada na raiz |
| `fonte/icon.webp` | — | n/a | Não referenciado pelo HTML — candidato a limpeza/análise adicional |
| `docs/informacoes-coletadas.md` | — (contexto de domínio/identidade) | n/a | Pesquisa de dados do estabelecimento; não consumida pelo app |
| `fotos-originais/` (58 arquivos) | — | n/a | Material de origem (fotos/testes/metadados); não consumido pelo app |
| `.agents/`, `AGENTS.md`, `.reversa/` | — | n/a | Ferramenta Reversa, fora do legado |
| `.git/` | — | n/a | Metadados de versionamento, fora do legado |

## 4. Unit → arquivos de spec gerados

| Unit | Arquivos gerados | Globais relacionados |
|---|---|---|
| `catalogo` | `requirements.md`, `design.md`, `tasks.md` | `user-stories/consulta-ao-cardapio.md` |
| `busca-filtros` | `requirements.md`, `design.md`, `tasks.md` | `user-stories/consulta-ao-cardapio.md` |
| `detalhe-item` | `requirements.md`, `design.md`, `tasks.md` | `user-stories/consulta-ao-cardapio.md`, `user-stories/pedido-pelo-whatsapp.md` |
| `sacolinha` | `requirements.md`, `design.md`, `tasks.md` | `user-stories/pedido-pelo-whatsapp.md` |
| `pedido-whatsapp` | `requirements.md`, `design.md`, `tasks.md`, `contracts.md` | `user-stories/pedido-pelo-whatsapp.md` |
| `identidade-contato` | `requirements.md`, `design.md`, `tasks.md` | `user-stories/consulta-ao-cardapio.md` |
| `acessibilidade-navegacao` | `requirements.md`, `design.md`, `tasks.md` | ambos os user stories |
| `empacotamento-publicacao` | `requirements.md`, `design.md`, `tasks.md` | — |

## 5. Lacunas e candidatos a análise adicional

- 🟢 **Q1:** o processo de geração foi confirmado (externo, IA/Muse, enviado via navegador); a reimplementação deve ter script reproduzível (coberto por `empacotamento-publicacao`).
- 🟡 `docs/informacoes-coletadas.md` e `fotos-originais/` são contexto/material de origem, sem unit; continuam n/a.
- 🟡 `fonte/icon.webp` e `favicon-logo.png` (raiz) não são referenciados pelo HTML; `favicon-logo.png` é coberto indiretamente como ativo de marca.
- 🟢 `README.md` está coberto, mas contém afirmações divergentes do artefato (imagens em assets/base64; "gin some" × desabilitado); correções apontadas nas units.
- 🔴 Sem testes automatizados; `tasks.md` de cada unit lista testes a criar.

## 6. Cobertura das units (checklist)

| Unit | requirements | design | tasks | opcionais | Status |
|---|---|---|---|---|---|
| catalogo | ✅ | ✅ | ✅ | — | completa |
| busca-filtros | ✅ | ✅ | ✅ | — | completa |
| detalhe-item | ✅ | ✅ | ✅ | — | completa |
| sacolinha | ✅ | ✅ | ✅ | — | completa |
| pedido-whatsapp | ✅ | ✅ | ✅ | ✅ contracts.md | completa |
| identidade-contato | ✅ | ✅ | ✅ | — | completa |
| acessibilidade-navegacao | ✅ | ✅ | ✅ | — | completa |
| empacotamento-publicacao | ✅ | ✅ | ✅ | — | completa |
