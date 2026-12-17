# Identidade e Contato, Design Técnico

> Unit `identidade-contato` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `inventory.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `CONFIG` | `{whatsappUrl, ginExtraCents, maxQuantity}` | objeto congelado | `whatsappUrl = https://wa.me/+5579998497510`; `ginExtraCents = 500`; `maxQuantity = 99` | 🟢 L406 |
| `applyWhatsappLinks` | `()` | `void` | Define `href` dos `[data-whatsapp-link]` e atualiza texto/ARIA do gin | 🟢 L2674 |
| `Money.format` | `(cents: number)` | `string` | Usado para formatar o acréscimo do gin | 🟢 L413 |
| Tokens CSS | `--sea`, `--sea-deep`, `--turq`, `--palm`, `--palm-bright`, `--sun`, `--coral`, `--sand`, `--bg`, `--card`, `--ink`, `--muted`, `--line`, `--chip`, `--price`, `--shadow` | — | Tema claro; sobrescritos no escuro | 🟢 L25–L32 |
| Meta tags | `<title>`, `description`, `og:*`, `twitter:card`, `viewport`, `color-scheme` | — | OG/Twitter só no `index.html` raiz | 🟢 L3–L20 |
| Links fixos | `[data-whatsapp-link]` (hero/rodapé), Instagram (hero/rodapé) | — | WhatsApp dinâmico; Instagram estático | 🟢 L264–L265, L296–L297 |

## Fluxo Principal

1. 🟢 O `<head>` declara `lang="pt-BR"`, `viewport`, `color-scheme`, título/descrição, favicon, fontes Google e o CSS inline (L1–L23).
2. 🟢 O CSS define os tokens de cor no `:root` e variantes escuras em `@media (prefers-color-scheme: dark)` (L24–L32).
3. 🟢 O `<body>` renderiza o hero com badge, título, slogan, subtítulo e CTAs; o rodapé com nome, localização, links, versículo e crédito (L254–L302).
4. 🟢 Os botões de WhatsApp do hero e do rodapé carregam `data-whatsapp-link` e `href="#"` inicialmente (L264, L296).
5. 🟢 No bootstrap, `applyWhatsappLinks()` roda antes dos renders (L2940) e:
   - percorre `document.querySelectorAll("[data-whatsapp-link]")` e define `link.href = CONFIG.whatsappUrl` (L2675–L2677);
   - define `#ginPrice.textContent = "+ " + Money.format(CONFIG.ginExtraCents)` (L2678);
   - define `#ginCheck.setAttribute("aria-label", "Com gin, acréscimo de " + Money.format(CONFIG.ginExtraCents))` (L2679–L2680).
6. 🟢 Os links de Instagram são estáticos: `https://www.instagram.com/caribeachbar`, exibindo "@caribeachbar" (L265, L297).
7. 🟢 O botão de pedido da sacolinha não pertence a esta unit (é atualizado por `refreshCartOrderLink`), mas usa a mesma `CONFIG.whatsappUrl`.

## Fluxos Alternativos

- 🟢 **Tema escuro:** media query troca as variáveis; não há alternância manual nem armazenamento de preferência (L30–L32).
- 🟢 **Fontes indisponíveis:** CSS usa `font-family: "Baloo 2", system-ui, sans-serif` e `"Nunito Sans", system-ui, sans-serif` (L35, L49, L85).
- 🟢 **Fonte/OG divergentes entre artefatos:** o `fonte/index.html` não tem OG e usa `assets/favicon.png`; a raiz tem OG e favicon base64 (L7–L20 da raiz).
- 🟢 **Elemento ausente no DOM:** `applyWhatsappLinks` acessa `els.ginPrice`/`els.ginCheck`; a ausência quebra o bootstrap (dependência de 41 ids).
- 🟢 **Q9:** horário, telefone fixo e endereço completo não são exibidos por enquanto; dados só entram após confirmação oficial do restaurante.

## Dependências

- 🟢 `CONFIG` (WhatsApp, gin, maxQuantity) e `Money.format`.
- 🟢 DOM: `[data-whatsapp-link]`, `#ginPrice`, `#ginCheck`; HTML de hero/rodapé e metadados.
- 🟢 CSS inline (tokens, fontes, tema, breakpoints).
- 🟢 `assets/favicon.png`, `assets/hero-mesa-coqueiros.webp` (fonte) ou base64 (raiz), `og-cover.jpg`, `favicon-logo.png`.
- 🟢 Serviços externos: Google Fonts (HTTPS), Instagram, WhatsApp (link).
- 🟡 `docs/informacoes-coletadas.md` é referência de pesquisa, não insumo de runtime.

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Identidade textual/visual estática no HTML/CSS, sem CMS | L9–L32, L254–L302 | 🟢 |
| WhatsApp centralizado em `CONFIG`; aplicado no bootstrap | L406–L410, L2674–L2681 | 🟢 |
| Instagram duplicado em dois links fixos | L265, L297 | 🟢 |
| Fontes via Google Fonts com fallback do sistema | L21–L23, CSS L35/L49 | 🟢 |
| Tema claro/escuro automático por preferência do SO | L30–L32 | 🟢 |
| Preço/ARIA do gin derivados de `CONFIG` | L2678–L2680 | 🟢 |
| Open Graph/favicon embutido apenas na raiz | L7–L20; fonte L7–L8 | 🟢 |
| Ausência deliberada de horário/endereço completo/biografia | HTML; `docs/informacoes-coletadas.md` L30–L33; **Q9** | 🟢 (ausência confirmada pelo usuário) |

## Estado Interno

- 🟢 Nenhum estado de aplicação próprio; a unidade é majoritariamente HTML/CSS e uma função de bootstrap.
- 🟢 `applyWhatsappLinks` altera `href` dos links e textos/ARIA do gin uma vez; não há reaplicação em runtime.
- 🟢 Tema/movimento são preferências do navegador (CSS), não estado da aplicação.
- 🟢 Nenhum dado de contato é persistido/armazenado.

## Observabilidade

- 🟢 Nenhum log/métrica/trace; não há verificação de carregamento de fontes ou de links.
- 🟢 Nenhum monitoramento de cliques em WhatsApp/Instagram.

## Riscos e Lacunas

- 🟢 **Q9:** manter a ausência de horário/telefone fixo/endereço completo; aguardar confirmação oficial do restaurante (dados de pesquisa em `docs/informacoes-coletadas.md` não são confirmados).
- 🟢 **BR-46:** a nota fixa "R$ 5,00" na categoria Drinks não deriva de `CONFIG.ginExtraCents`; risco de divergência.
- 🟢 Instagram duplicado; mudança exige editar dois pontos no HTML (em ambos os artefatos).
- 🟡 Open Graph com URL/domínio Netlify e `?v=3` fixos; mudança de domínio/capa exige edição manual e possível cache-busting.
- 🟡 Fontes externas sem versão/SRI; CDN de terceiro pode mudar ou ficar indisponível (fallback visual apenas).
- 🟡 CSS moderno (`color-mix`, `:has`, `svh`) sem fallback para navegadores antigos.
- 🟡 Sem auditoria de contraste/acessibilidade; ausência de testes visuais.
- 🟢 Alterações precisam ser replicadas em raiz e fonte (artefato base64 × referências a assets).
