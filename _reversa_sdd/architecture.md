# Arquitetura — caribe-beach-bar-cardapio

> Gerado pelo **Arquiteto** (Reversa 1.3.7) em 2026-12-17
> Base: `inventory.md`, `code-analysis.md`, `data-dictionary.md`, `domain.md`, `state-machines.md`, `permissions.md`, `soul.md`, `.reversa/context/*.json`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA
> **Atualização de validação (Revisor, 2026-12-17):** decisões Q1–Q13 em `questions.md`; ver seção 14 para as mudanças de alvo.

## 1. Resumo executivo

🟢 O **Cardápio Online do Caribe Beach Bar** é uma **aplicação web estática de página única**, escrita em HTML, CSS e JavaScript vanilla em um único `index.html` autocontido (imagens em base64), com o catálogo embutido (`MENU_DATA`). O cliente navega, busca/filtra, escolhe variantes/gin/quantidade, monta uma sacolinha em memória e envia o pedido em uma única mensagem para o WhatsApp da casa por deep link. O mantenedor edita o HTML (e a fonte `fonte/index.html` + `assets/`) e publica a raiz via Netlify, sem etapa de build.

🟢 **Estilo:** SPA estática + MVC inline + dados embutidos + estado de cliente em memória + integração por deep link. **Sem** backend, banco, autenticação, API, fila, worker, CMS ou build.

## 2. Fluxo de dados e controle (visão de alto nível)

```mermaid
flowchart LR
    D["MENU_DATA<br/>124 itens, 6 categorias"] --> C["MenuCatalog<br/>modelo"]
    C --> F["Filtro + busca normalizada<br/>categoria e texto"]
    F --> MV["MenuView<br/>HTML do cardápio"]
    MV --> UI["DOM / cliente"]
    UI --> DS["Detalhe<br/>OrderSelection<br/>variante, gin, quantidade, observação"]
    DS --> CART["Cart / CartLine<br/>sacolinha em memória"]
    CART --> CV["CartView / FAB"]
    CART --> WM["WhatsAppMessage<br/>mensagem + URL"]
    WM --> WA["wa.me?text=...<br/>WhatsApp do cliente"]
    CFG["CONFIG<br/>WhatsApp, gin, limite"] --> DS
    CFG --> CART
    CFG --> WM
    CFG --> C
```

🟢 O controle é de **duas direções**: eventos do usuário atualizam estado (`uiState`, `selection`, `cart`), e o controller re-renderiza as views (innerHTML) e aplica propriedades/atributos no DOM.

## 3. Restrições e atributos de qualidade

| Aspecto | Situação | Confiança |
|---|---|---|
| Runtime | Navegador do cliente; sem servidor de aplicação | 🟢 |
| Armazenamento | Nenhum storage; sacolinha em memória | 🟢 |
| Build/deploy | Sem build; Netlify publica a raiz; branch `main` | 🟢 |
| Dependências | Google Fonts (externo); nenhuma biblioteca JS | 🟢 |
| Responsividade | CSS com breakpoints 560px/760px; viewport; safe-area | 🟢 |
| Tema | Claro/escuro automático por `prefers-color-scheme` | 🟢 |
| Acessibilidade | Diálogos, foco, ARIA, teclado, reduced-motion; sem auditoria/teste | 🟢/🟡 |
| Idioma | Conteúdo em pt-BR; `lang="pt-BR"` | 🟢 |
| Performance | HTML de 6,1 MB com 134 imagens base64; `loading="lazy"` nas imagens | 🟢 |
| Testes | Nenhum automatizado; caso de referência no README | 🟢 |
| Observabilidade | Nenhuma (sem logs/analytics/erros) | 🟢 |
| Segurança | Sem autenticação/dados pessoais; regras só no cliente; workflow com escrita | 🟢 |

## 4. Containers e deployment

Ver **[c4-containers.md](c4-containers.md)** e **[c4-context.md](c4-context.md)**.

- 🟢 **Aplicação Web Estática** (execução): `index.html` raiz; HTML/CSS/JS inline; imagens base64; favicon embutido; Open Graph.
- 🟢 **Fonte de Autoria** (manutenção, não execução): `fonte/index.html` + `assets/` (133 imagens). Igual à raiz em CSS/JS/dados; imagens por caminho e sem metadados OG.
- 🟢 **Publicação:** Netlify (`publish = "."`, `command = ""`); `/assets/*` com 7 dias de cache; `/index.html` revalida.
- 🟢 **Entrega/CI:** GitHub branch `main`; workflow `.github/workflows/extrair-pacotes.yml` extrai zips de `pacotes/` e commita (não faz build/teste/deploy).
- 🟢 **Q1:** o `index.html` raiz é gerado fora do repositório por processo assistido por IA (Muse), a partir de fonte+assets, e enviado via navegador; sem script versionado. A reimplementação deve criar build reproduzível.

## 5. Componentes internos

Ver **[c4-components.md](c4-components.md)**.

| Módulo/Componente | Camadas | Responsabilidade | Evidência | Perfil |
|---|---|---|---|---|
| `catalogo` | Model + View | Estrutura do catálogo, preços, renderização | L404–L623, L627–L2526, L2531–L2606 | Médio |
| `busca-filtros` | Model + View + Controller | Busca normalizada, chips, filtro, estado vazio | L457–L518, L2540–L2605, L2668–L2721 | Médio |
| `detalhe-item` | Model + View + Controller | Seleção de variante/gin/quantidade/observação | L597–L616, L2608–L2617, L2744–L2796 | Médio |
| `sacolinha` | Model + View + Controller | Carrinho, mesclagem, totais, FAB, toast | L521–L571, L2619–L2651, L2799–L2868 | Médio |
| `pedido-whatsapp` | Model + Controller | Mensagem formatada e deep link | L574–L594, L2674–L2681, L2806–L2810 | Baixo |
| `identidade-contato` | HTML/CSS + Config | Marca, links, textos, fontes, cores | L254–L302, L9–L32, L406–L410 | Baixo |
| `acessibilidade-navegacao` | Controller + CSS | Overlays, foco, teclado, ARIA, tema/movimento | L2724–L2741, L2920–L2937, L30–L32, L251 | Médio |
| `empacotamento-publicacao` | Artefatos/CI | Artefato base64, fonte, deploy, cache, workflow | `index.html`, `fonte/`, `netlify.toml`, workflow | Baixo |

## 6. Fluxos principais

1. 🟢 **Carga:** `MENU_DATA` → `Category/MenuGroup/MenuItem/Variant` → `MenuCatalog` → `renderChips` + `renderMenu`.
2. 🟢 **Busca/filtro:** input/chip → `uiState` → `catalog.filter` → `MenuView` → contagem/estado vazio.
3. 🟢 **Detalhe:** clique em item → `OrderSelection` → `fillDetail`/`refreshSelection` → variante/gin/quantidade/observação → `cart.add`.
4. 🟢 **Sacolinha:** `Cart` (mesclagem por chave, limites, remoção) → `CartView`/FAB → `renderCart` → total.
5. 🟢 **Pedido:** `WhatsAppMessage.format/orderUrl` → `href` do botão → deep link externo do WhatsApp.
6. 🟢 **Manutenção (fora do runtime):** editar `fonte/index.html` + `assets/` → (processo desconhecido) → `index.html` base64 → deploy Netlify.
7. 🟢 **Importação de pastas:** push em `pacotes/` → workflow descompacta e commita (usado na carga inicial em dez/2026).

## 7. Dados e persistência

- 🟢 **Fonte única do catálogo:** `const MENU_DATA` (array literal, L627–L2526); 6 categorias, 13 grupos, 124 itens, 44 variantes, 124 fotos.
- 🟢 **Estado transitório:** `catalog`, `cart`, `uiState`, `selection` e variáveis de DOM; perdido ao recarregar.
- 🟢 **Nenhum banco, DDL, migration, ORM, localStorage/sessionStorage/indexedDB, cookies, analytics ou rede.**
- 🟢 Dicionário de dados: `data-dictionary.md`; modelo conceitual: `erd-complete.md`.
- 🟢 **Q2:** fonte autoritativa = transcrição do cardápio físico (2026-12-12), atualizada manualmente pelo desenvolvedor; preços ainda aguardam conferência item a item.

## 8. Integrações externas

| Integração | Tipo/direção | Protocolo/formato | Autenticação | Falha/efeito | Confiança |
|---|---|---|---|---|---|
| **WhatsApp** | Saída (deep link) | URL `wa.me?text=...`; texto codificado | Nenhuma | Sem app/site, o link não abre a conversa; não há retorno/status | 🟢 |
| **Google Fonts** | Saída (CDN) | HTTPS; CSS/fontes | Nenhuma | Fallback CSS `system-ui, sans-serif` | 🟢 |
| **Instagram** | Link externo | HTTPS | Nenhuma | Apenas navegação; falha não afeta o app | 🟢 |
| **Netlify** | Deploy/hospedagem | Integração GitHub; HTTPS; headers | Conta do provedor | Site indisponível se o deploy falhar | 🟢 |
| **GitHub + Actions** | Repositório/CI | Git; workflow YAML; `actions/checkout@v4` | Token do GitHub (permissões do repo) | Workflow só em push de `pacotes/**` | 🟢 |

🟢 Não há APIs REST/GraphQL produzidas/consumidas, webhooks, eventos, filas, e-mails, pagamentos ou push notifications no código.

## 9. Segurança, privacidade e acessibilidade

- 🟢 Sem login, sessão, RBAC, ACL, dados pessoais, cookies ou analytics.
- 🟢 Regras de negócio rodam no cliente (quantidade 99, gin por variante, limites de observação); não são controle de segurança.
- 🟢 `.gitignore` cobre segredos/credenciais e artefatos locais; não há segredos detectados no repositório.
- 🟢 Dados e preços são públicos por natureza; `publish = "."` pode expor `fonte/`, `fotos-originais/` e `docs/` (🟡 validar).
- 🟡 Workflow tem `contents: write` e dispara por push em `pacotes/**`; quem tem push pode alterar arquivos via zips.
- 🟢 Acessibilidade: diálogos modais, fundo inerte, foco preso/restaurado, `Esc`, ARIA, reduced-motion, tema automático.
- 🟡 Sem auditoria de acessibilidade nem teste com leitor de tela; uso de CSS moderno (`:has`, `color-mix`, `svh`) sem fallback.

## 10. Dívidas técnicas e riscos

| ID | Dívida | Evidência | Impacto | Confiança |
|---|---|---|---|---|
| DT-01 | Código duplicado em `index.html` e `fonte/index.html` | comparação idêntica (CSS/JS/dados); raiz com base64 | Alto risco de divergência | 🟢 |
| DT-02 | Sem build/script de empacotamento | processo atual externo (IA/Muse), sem script | Reprodução manual; requisito Q1 de criar build | 🟡 |
| DT-03 | HTML de 6,1 MB com 134 imagens base64 | `index.html`; 134 `data:image/` | Performance no primeiro carregamento | 🟢 |
| DT-04 | Sem testes automatizados | nenhum arquivo de teste; só caso manual no README | Regressões silenciosas | 🟢 |
| DT-05 | Sem validação de dados em runtime | `MenuItem`/`Variant` sem asserts; ids não verificados | Erros só em execução | 🟢 |
| DT-06 | README inconsistente com o artefato | README diz imagens em `assets/`; raiz é base64 | Orientação de manutenção incorreta | 🟢 |
| DT-07 | Workflow de pacotes com `git add -A` e escrita | workflow L6–L23; commits `6f88442`, `865a60e` | Auto-commit amplo; histórico pesado | 🟢 |
| DT-08 | `publish = "."` expõe pastas internas | `netlify.toml` L3–L4; árvore do repo | Exposição de fonte/fotos/docs | 🟡 |
| DT-09 | Sem CMS/fonte estruturada | `MENU_DATA`; Q2: transcrição do cardápio físico | Atualização manual pelo desenvolvedor; preços a conferir | 🟡 |
| DT-10 | Sacolinha sem persistência | `Cart` em memória; sem storage | Pedido perdido ao recarregar | 🟢 |
| DT-11 | Instagram duplicado fora de `CONFIG` | L265, L297 | Edição em dois lugares | 🟢 |
| DT-12 | Nota de gin fixa "R$ 5,00" | L1374 vs. `CONFIG.ginExtraCents` | Inconsistência se o valor mudar | 🟢 |
| DT-13 | `CONFIG` aplicada só no bootstrap | `applyWhatsappLinks` L2674, L2940 | Alterações em runtime não refletem | 🟢 |
| DT-14 | Sem integração com histórico do navegador | sem `pushState`/`hashchange` | Botão Voltar sai do app; sem deep link de item | 🟡 |
| DT-15 | CSS moderno sem fallback | `:has`, `color-mix`, `svh` | Incompatibilidade em navegadores antigos | 🟡 |
| DT-16 | Sem auditoria de acessibilidade | ausência de testes | Barreiras não detectadas | 🟡 |
| DT-17 | Chave de linha com separador `|` | L534 | Colisão teórica se dados contiverem `|` | 🟢 |
| DT-18 | Fontes externas sem SRI/versão fixa | L21–L23 | Dependência de terceiro; mudança visual | 🟡 |
| DT-19 | Sem logs/observabilidade | ausência no código | Difícil diagnosticar incidentes | 🟢 |

## 11. Lacunas e decisões pendentes

Consolidado de `soul.md` e `domain.md`:
- 🟢 **Q1:** processo confirmado (externo, IA/Muse); reimplementação exige build reproduzível.
- 🟢 **Q2:** fonte autoritativa = transcrição do cardápio físico; atualização manual pelo desenvolvedor; preços a conferir item a item.
- 🟢 **Q3:** fluxo de `pacotes/` foi uso único na carga inicial; documentar como carga eventual ou remover.
- 🟢 **Q5:** persistir a sacolinha em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após o envio.
- 🟢 **Q6/Q7:** apenas observação livre; escopo restrito a cardápio + WhatsApp, sem backend/pagamento/entrega/status/estoque.
- 🟢 **Q4:** publicar apenas o cardápio; restringir a saída ou bloquear as pastas de manutenção.
- 🟢 **Q7:** disponibilidade/estoque/pagamento/entrega fora do escopo confirmado.
- 🟢 **Q8:** manter o comportamento atual (desabilitar com dica); corrigir o README.
- 🟡 Alvo de navegadores suportados e requisitos de acessibilidade.
- 🟡 Necessidade de versão/auditoria do catálogo.

## 12. Artefatos relacionados

| Artefato | Papel |
|---|---|
| `inventory.md`, `dependencies.md` | Superfície do projeto (Scout) |
| `soul.md` | Síntese de propósito/entidades/decisões |
| `code-analysis.md`, `data-dictionary.md`, `flowcharts/*.md` | Escavação (Arqueólogo) |
| `domain.md`, `state-machines.md`, `permissions.md`, `adrs/*.md` | Regras, estados, permissões, ADRs (Detetive) |
| `c4-context.md`, `c4-containers.md`, `c4-components.md` | Diagramas C4 (Arquiteto) |
| `erd-complete.md` | ERD conceitual (Arquiteto) |
| `traceability/spec-impact-matrix.md` | Matriz de impacto (Arquiteto) |
| `.reversa/context/surface.json`, `modules.json` | Dados estruturados para agentes |

## 13. Confiança

🟢 A arquitetura foi extraída do código, dos metadados, do workflow e do histórico Git. 🟢 **Q1–Q13 (Revisor, 2026-12-17)** esclareceram o processo de empacotamento e as decisões de negócio; permanecem pendências residuais registradas em `gaps.md`.

## 14. Decisões de validação (Revisor, 2026-12-17)

- 🟢 **Q1/Q4:** o processo de geração atual é externo (IA/Muse); a reimplementação deve ter build reproduzível e publicar apenas o cardápio (ou bloquear as pastas de manutenção).
- 🟢 **Q2/Q13:** fonte do cardápio = transcrição do cardápio físico; manutenção manual pelo desenvolvedor; validação de dados em build/teste e ids explícitos/estáveis para grupos e variantes.
- 🟢 **Q3:** fluxo `pacotes/` foi uso único; manter como carga em massa eventual ou remover.
- 🟢 **Q5:** a sacolinha passa a persistir em `localStorage` com expiração curta e limpeza após o envio (legado: apenas memória).
- 🟢 **Q6/Q7:** apenas observação livre; escopo restrito a cardápio + WhatsApp, sem backend, pagamento, entrega, status, estoque ou disponibilidade.
- 🟢 **Q8/Q9:** gin desabilitado com dica em variante sem álcool (README a corrigir); não exibir horário/telefone fixo/endereço completo até confirmação oficial.
- 🟢 **Q10/Q11/Q12:** busca passa a indexar labels de variante/grupo; meta WCAG 2.1 AA e navegadores dos últimos 2 anos; formato da mensagem é contrato vigente a validar com o restaurante na entrega.
