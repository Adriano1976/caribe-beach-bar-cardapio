# Identidade e Contato

> Unit `identidade-contato` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `README.md`, `docs/informacoes-coletadas.md`, `domain.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 Apresenta a identidade do Caribe Beach Bar e os canais de contato: nome, localização resumida, textos do hero e do rodapé, links de WhatsApp e Instagram, fontes, paleta de cores, tema automático claro/escuro, título/descrição da página e metadados de compartilhamento (Open Graph, apenas no artefato raiz). Não inclui catálogo, carrinho ou regras de pedido.

## Responsabilidades

- 🟢 Exibir marca, slogan, localização e textos institucionais do quiosque.
- 🟢 Exibir e manter os links de WhatsApp e Instagram.
- 🟢 Aplicar `CONFIG.whatsappUrl` aos links fixos e derivar o preço/ARIA do acréscimo de gin.
- 🟢 Aplicar a identidade visual (fontes, cores/tema, ícone/favicon) e o idioma pt-BR.
- 🟢 Prover metadados de título/descrição e compartilhamento social.

## Regras de Negócio

- 🟢 **BR-36:** a página exibe nome, localização resumida (orla da Aruana — Aracaju/SE), slogan, Instagram (@caribeachbar), WhatsApp, versículo e aviso de preços/fotos ilustrativas.
- 🟢 **BR-37:** a página **não** exibe horário de funcionamento, telefone fixo, endereço completo, avaliações, biografia nem nomes de proprietários.
- 🟢 **BR-38:** não há cadastro, login, coleta de dados pessoais, cookies, analytics ou rastreamento.
- 🟢 **BR-39:** o catálogo e os contatos são públicos por natureza (HTML estático).
- 🟢 **BR-40:** o Instagram está duplicado em dois links fixos (hero e rodapé), fora de `CONFIG`; o WhatsApp é centralizado em `CONFIG`.
- 🟢 O `CONFIG.ginExtraCents` é exibido como `+ R$ 5,00` no detalhe e usado no `aria-label` do checkbox; a nota da categoria Drinks tem o texto fixo "R$ 5,00" (BR-46).
- 🟢 A localização exibida é "Orla da Aruana — Aracaju, Sergipe" e "Quiosque à beira-mar, durante o dia".
- 🟢 O crédito do rodapé informa que os preços seguem o cardápio da casa e que as fotos são ilustrativas.
- 🟢 O `docs/informacoes-coletadas.md` registra a preferência de não incluir biografia nem nomes do proprietário; o HTML confirma a ausência.
- 🟢 **Q9 (2026-12-17):** não exibir horário de funcionamento, telefone fixo e endereço completo por enquanto; manter apenas nome, "Orla da Aruana — Aracaju, Sergipe", Instagram @caribeachbar e WhatsApp (79) 99849-7510. Quando o restaurante confirmar endereço/horários oficiais, incluir no rodapé e nos metadados.

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Exibir o título "Caribe Beach Bar — Cardápio", a descrição da página e o idioma `pt-BR`. | Must | 🟢 | `<title>` e `<meta name="description">` presentes; `<html lang="pt-BR">`. |
| RF-02 | Exibir no hero: badge de localização, título, slogan, subtítulo e CTAs de WhatsApp e Instagram. | Must | 🟢 | Hero contém "Orla da Aruana · Aracaju/SE", "Caribe Beach Bar", "Pé na areia, sabor de praia" e os dois botões. |
| RF-03 | Exibir no rodapé nome, localização resumida, links de WhatsApp/Instagram, versículo e crédito. | Should | 🟢 | Rodapé contém "Caribe Beach Bar", "Orla da Aruana — Aracaju, Sergipe", os dois links, o versículo e o crédito. |
| RF-04 | Aplicar `CONFIG.whatsappUrl` aos links fixos de WhatsApp (hero/rodapé), sem parâmetro `text`. | Must | 🟢 | `href` dos dois links = URL configurada. |
| RF-05 | Exibir os dois links do Instagram apontando para `https://www.instagram.com/caribeachbar`. | Must | 🟢 | Ambos os CTAs têm o mesmo `href` e exibem "@caribeachbar". |
| RF-06 | Carregar as fontes Baloo 2 e Nunito Sans via Google Fonts, com fallback `system-ui, sans-serif` no CSS. | Should | 🟢 | `<link>` para fonts.googleapis.com; CSS com fallback. |
| RF-07 | Aplicar a paleta de cores e o tema automático claro/escuro via `prefers-color-scheme`. | Should | 🟢 | Tokens CSS definidos; tema escuro sobrescreve variáveis. |
| RF-08 | Atualizar `#ginPrice` e o `aria-label` de `#ginCheck` com `Money.format(CONFIG.ginExtraCents)`. | Should | 🟢 | Com 500 → "+ R$ 5,00" e aria-label "Com gin, acréscimo de R$ 5,00". |
| RF-09 | Não exibir horário, telefone fixo, endereço completo, avaliações, biografia ou nomes de proprietários (Q9: manter ausente até confirmação oficial do restaurante). | Must | 🟢 | Nenhum desses dados aparece no HTML; dados só entram após confirmação oficial. |
| RF-10 | Incluir metadados Open Graph/Twitter e imagem de compartilhamento no artefato raiz. | Should | 🟢 | `index.html` raiz contém `og:title`, `og:description`, `og:image` (og-cover.jpg?v=3), `og:url`, `twitter:card`. |
| RF-11 | Exibir favicon/ícone da marca: embutido em base64 na raiz e `assets/favicon.png` no fonte. | Should | 🟢 | `<link rel="icon">` presente nas duas cópias com a respectiva origem. |
| RF-12 | Declarar `viewport` e `color-scheme` para responsividade e temas. | Should | 🟢 | Metadados presentes no `<head>`. |
| RF-13 | Manter o conteúdo acessível em pt-BR e com textos alternativos nas imagens de marca. | Should | 🟢 | `lang="pt-BR"`; imagens de hero/categoria com `alt`. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Desempenho | `preconnect` para Google Fonts; fontes carregadas via CSS externo. | `index.html` L21–L23 | 🟢 |
| Acessibilidade | Idioma declarado, alts, foco visível e tema respeitando preferência do sistema. | L2, L256–L302, CSS L25–L32, L97, L141 | 🟢 |
| Privacidade | Nenhum script de analytics/cookies; links sociais só navegam ao clique. | Ausência de scripts de terceiros; L264–L265, L296–L297 | 🟢 |
| Portabilidade | Fallback de fonte do sistema; site funciona sem o Google Fonts. | CSS `font-family` com `system-ui, sans-serif` | 🟢 |
| Segurança | Links externos abrem em nova aba com `rel="noopener"`. | L264–L265, L296–L297 | 🟢 |
| Compatibilidade | CSS moderno (`color-mix`, `:has`, `svh`) sem fallback; usar navegadores atuais. | CSS L35, L62, L46 | 🟡 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: identidade na carga da página
Dado o site aberto no navegador
Quando a página é carregada
Então o título é "Caribe Beach Bar — Cardápio" e o hero exibe a marca e a localização "Orla da Aruana · Aracaju/SE"

🟢 Cenário: links de WhatsApp
Dado o site carregado
Quando o bootstrap executa applyWhatsappLinks
Então os links de WhatsApp do hero e do rodapé apontam para CONFIG.whatsappUrl sem parâmetro text

🟢 Cenário: Instagram
Dado o site carregado
Quando o cliente clica em qualquer um dos links @caribeachbar
Então o destino é "https://www.instagram.com/caribeachbar"

🟢 Cenário: preço do gin exibido
Dado CONFIG.ginExtraCents = 500
Quando a página inicializa
Então "Com gin" exibe "+ R$ 5,00" e o aria-label informa acréscimo de R$ 5,00

🟢 Cenário: dados ausentes de propósito
Dado o HTML renderizado
Então não há horário de funcionamento, telefone fixo, endereço completo, avaliação, biografia ou nome de proprietário

🟢 Cenário: tema automático
Dado o sistema operacional em preferência escura
Quando a página é exibida
Então as variáveis do tema escuro são aplicadas e o texto permanece legível

🟢 Cenário: compartilhamento social
Dado o index.html raiz publicado
Quando o link é compartilhado em um app que lê Open Graph
Então título, descrição e imagem og-cover.jpg?v=3 são oferecidos

🟢 Cenário: dados não confirmados (Q9)
Dado o site publicado
Quando o cliente consulta a página
Então horário, telefone fixo e endereço completo não são exibidos
E apenas nome, orla da Aruana — Aracaju/Sergipe, Instagram @caribeachbar e WhatsApp de pedidos são mostrados
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Marca, localização e hero | Must | Identidade e orientação do cliente |
| Links de WhatsApp/Instagram | Must | Contato e pedido |
| Rodapé com crédito/aviso | Should | Transparência |
| Tema/fontes/paleta | Should | Experiência visual |
| Metadados Open Graph/favicon | Should | Compartilhamento |
| Preço/ARIA do gin | Should | Consistência de preço |
| Horário/telefone/endereço completo | Won't (Q9: não exibir até confirmação oficial) | Decisão confirmada; aguarda dados oficiais do restaurante |
| Biografia / nomes do proprietário | Won't (preferência registrada) | Preferência do cliente |

## Rastreabilidade de Código

| Arquivo | Elemento | Cobertura |
|---|---|---|
| `index.html` | `<title>`, description, OG/Twitter (L9–L20) | 🟢 |
| `index.html` | Google Fonts e CSS de tema (L21–L32) | 🟢 |
| `index.html` | Hero (L256–L269) e rodapé (L291–L302) | 🟢 |
| `index.html` | `CONFIG` (L406–L410) e `applyWhatsappLinks` (L2674–L2681) | 🟢 |
| `fonte/index.html` | cópia sem OG e com favicon em `assets/` | 🟢 |
| `docs/informacoes-coletadas.md` | pesquisa de dados/endereço/telefone e preferências | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q9:** não exibir horário/telefone fixo/endereço completo por enquanto; incluir somente após confirmação oficial do restaurante. 🔴 **Pendência externa:** existem dados de pesquisa não confirmados em `docs/informacoes-coletadas.md`.
- 🟢 **BR-46:** nota fixa do gin na categoria Drinks pode divergir de `CONFIG.ginExtraCents`.
- 🟢 Instagram duplicado em dois links, fora de `CONFIG`.
- 🟡 Sem testes/aferição de contraste e tema; sem auditoria de acessibilidade.
- 🟡 Sem CMS/fonte de identidade; texto e link são editados no HTML (consequência da arquitetura estática).
