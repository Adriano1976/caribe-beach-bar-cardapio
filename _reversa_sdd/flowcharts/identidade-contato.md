# Fluxograma — Módulo `identidade-contato`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código).
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Identidade visual e textual da casa: marca, localização, contatos, links sociais, rodapé, fontes e tokens de cor. Não inclui regras de catálogo/pedido.

## Fluxo principal

```mermaid
flowchart TD
    A["<head>: title, description, OG/Twitter (só no index raiz), favicon, Google Fonts, CSS"] --> B["Tokens CSS :root (cores claras) e prefers-color-scheme: dark"]
    B --> C["Hero: badge de localização, h1 'Caribe Beach Bar', loc, sub, CTAs"]
    C --> D["CTA WhatsApp (data-whatsapp-link) e CTA Instagram (href fixo)"]
    D --> E["Rodapé: nome, endereço resumido, links WhatsApp/Instagram, versículo, crédito"]
    E --> F["Bootstrap: applyWhatsappLinks() (L2674)"]
    F --> G["href dos CTAs WhatsApp = CONFIG.whatsappUrl"]
    F --> H["#ginPrice e aria-label do gin = CONFIG.ginExtraCents"]
    G --> I["Botão da sacolinha monta URL com texto (módulo pedido-whatsapp)"]
```

## Conteúdo de marca observado 🟢

| Elemento | Valor | Onde |
|---|---|---|
| Título da página | `Caribe Beach Bar — Cardápio` | `<title>` L9 |
| Descrição | Cardápio do Caribe Beach Bar, na orla da Aruana, Aracaju — Sergipe. Sucos, almoço, petiscos, drinks e bebidas. | `meta description` L10 |
| Badge do hero | `Orla da Aruana · Aracaju/SE` | L259 |
| Título do hero | `Caribe Beach Bar` (com acento em "Beach Bar") | L260 |
| Local | `Pé na areia, sabor de praia` | L261 |
| Subtítulo | Sucos, moquecas, petiscos, drinks gelados e aquele almoço para dividir — confira o cardápio completo com preços. | L262 |
| Rodapé | `Orla da Aruana — Aracaju, Sergipe.` / `Quiosque à beira-mar, durante o dia.` | L294 |
| Versículo | `“Tudo posso naquele que me fortalece.”` | L299 |
| Crédito | `Preços conforme o cardápio da casa. Fotos meramente ilustrativas.` | L300 |
| Instagram | `@caribeachbar` com link `https://www.instagram.com/caribeachbar` | L265, L297 |
| WhatsApp | `https://wa.me/+5579998497510` via `CONFIG` | L407 |
| Fonte de título | `Baloo 2` (600, 700, 800) | L23 |
| Fonte de texto | `Nunito Sans` (400, 600, 700, 800, opsz 6..12) | L23 |
| Tema | Claro por padrão; escuro via `prefers-color-scheme: dark` | L25–L32 |
| Open Graph | imagem `og-cover.jpg?v=3`, URL do Netlify, locale `pt_BR`, Twitter card `summary_large_image` | L11–L20 (só no `index.html` raiz) |
| Favicon | Base64 no `index.html` raiz; `assets/favicon.png` no `fonte/index.html` | L7–L8 |

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| A URL do WhatsApp é a única fonte do número: hero, rodapé e sacolinha leem `CONFIG.whatsappUrl`. | L406–L410, L2674–L2677, L590–L593 | 🟢 |
| O link do Instagram está duplicado no HTML (hero e rodapé), fora de `CONFIG`; alterá-lo exige editar dois pontos. | L265, L297 | 🟢 |
| O valor do acréscimo do gin também é usado em texto visível ("+ R$ 5,00") e em `aria-label`, atualizados no bootstrap; a nota da categoria `drinks` contém o texto fixo "R$ 5,00" fora de `CONFIG`. | L2678–L2680, L1374 (dados) | 🟢 |
| A página não exibe horário de funcionamento, telefone fixo, endereço completo nem avaliações; o `docs/informacoes-coletadas.md` contém pesquisa que não é injetada no site. | HTML; `docs/informacoes-coletadas.md` | 🟢 |
| O site não usa nomes de proprietários nem biografia, conforme preferência registrada em `docs/informacoes-coletadas.md`. | docs L30–L33; HTML | 🟡 (preferência registrada; ausência no HTML é confirmada) |
| O acervo de identidade (logo/imagens) está em `assets/` e `og-cover.jpg`; `favicon-logo.png` e `fonte/icon.webp` não são referenciados por HTML. | assets; grep | 🟢 |
| A URL do Netlify está fixa nos metadados Open Graph do `index.html` raiz. | L15–L16 | 🟢 |
| O HTML não tem seção "sobre"; a identidade se resume a hero, rodapé e metadados. | HTML body | 🟢 |
| A paleta usa tokens CSS (`--sea`, `--sea-deep`, `--turq`, `--palm`, `--palm-bright`, `--sun`, `--coral`, `--sand`, `--bg`, `--card`, `--ink`, `--muted`, `--line`, `--chip`, `--price`, `--shadow`) com sobrescrita no tema escuro. | L25–L32 | 🟢 |

## Funções e métodos

| Função/método | Local | Papel |
|---|---|---|
| `applyWhatsappLinks()` | L2674 | aplica `CONFIG.whatsappUrl` aos links `[data-whatsapp-link]` e atualiza textos/ARIA do gin |
| `Money.format` | L413 | formata o valor do acréscimo exibido |
| `CONFIG` | L406 | configuração única de WhatsApp, acréscimo de gin e quantidade máxima |
