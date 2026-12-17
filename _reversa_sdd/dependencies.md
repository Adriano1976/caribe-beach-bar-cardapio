# Dependências — caribe-beach-bar-cardapio

> Gerado pelo **Scout** (Reversa 1.3.7) em 2026-12-17
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## 1. Resumo

🟢 O projeto **não possui gerenciador de pacotes** (sem `package.json`, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `requirements.txt`, `pom.xml`, `go.mod`, `Gemfile`, `Cargo.toml` ou `composer.json`). Não há dependências de desenvolvimento, scripts de build ou transpilação.

🟢 O runtime é o **navegador do cliente**. O site é publicado como arquivo estático pela Netlify (`publish = "."`, `command = ""` em `netlify.toml`).

## 2. Dependências em tempo de execução (o que o navegador carrega)

| Dependência | Versão / Valor | Origem | Uso | Confiança |
|---|---|---|---|---|
| Google Fonts — **Baloo 2** | pesos 600, 700, 800 | `https://fonts.googleapis.com/css2?...` | Títulos e marca | 🟢 |
| Google Fonts — **Nunito Sans** | pesos 400, 600, 700, 800 (opsz 6..12) | `https://fonts.googleapis.com/css2?...` | Textos e UI | 🟢 |
| **WhatsApp** (`wa.me`) | telefone `+55 79 99849-7510` | `CONFIG.whatsappUrl` | Envio do pedido e botões de contato | 🟢 |
| **Instagram** | `@caribeachbar` | link fixo no hero e no rodapé | Redes sociais | 🟢 |
| **Netlify** | site `https://caribe-beach-bar-cardapio.netlify.app/` | `netlify.toml` + metadados Open Graph | Hospedagem estática, cache por rota | 🟢 |

🟢 **APIs nativas do navegador usadas:** DOM/HTML, `inert`, `requestAnimationFrame`, `setTimeout`, `scrollIntoView`, `classList`, `closest`, `hidden`, atributos ARIA. CSS usa `prefers-color-scheme` e `prefers-reduced-motion`.

🟢 **Não usados:** `localStorage`, `sessionStorage`, `indexedDB`, `fetch`, `XMLHttpRequest`, service workers, Web Components, bibliotecas de terceiros.

## 3. Dependências de build / desenvolvimento

| Categoria | Situação |
|---|---|
| Gerenciador de pacotes | Nenhum 🟢 |
| Bundler / transpilador | Nenhum 🟢 |
| Framework de testes | Nenhum 🟢 |
| Linter / formatador | Nenhum 🟢 |
| Docker | Nenhum 🟢 |
| Ferramenta de publicação | Netlify (config declarativa) 🟢 |
| CI | GitHub Actions — `actions/checkout@v4` 🟢 |

🟡 O único workflow (`.github/workflows/extrair-pacotes.yml`) não faz build nem teste: apenas descompacta zips enviados em `pacotes/` e os commita de volta ao repositório.

## 4. Dados e ativos

| Item | Quantidade | Observação | Confiança |
|---|---|---|---|
| Categorias | 6 | `MENU_DATA` (inline) | 🟢 |
| Grupos | 13 | `MENU_DATA` (inline) | 🟢 |
| Itens | 124 | com 44 variantes e 124 fotos | 🟢 |
| `assets/` | 133 arquivos | 127 `.webp`, 4 `.jpg`, 1 `.jpeg`, 1 `.png`; todos referenciados pelo fonte | 🟢 |
| `fotos-originais/` | 58 arquivos | 54 `.jpg`, 2 `.json`, 1 `.webp`, 1 `.png`; não referenciados pelo app | 🟢 |
| Open Graph | `og-cover.jpg` | 1 imagem usada via URL no `index.html` raiz | 🟢 |

🟢 **Dados de negócio:** o catálogo inteiro (nomes, descrições, preços em centavos, variantes, `allowsGin`, fotos, notas) está embutido no HTML. Não há banco de dados, API ou CMS.

## 5. Atualização e geração do artefato

🟢 Conforme o `README.md`, para atualizar preço/item basta editar os dados no bloco **Model** do `index.html` (preço em centavos) e colocar a foto em `assets/`; o WhatsApp fica numa constante única (`CONFIG`). A publicação é feita por push na branch `main` (Netlify conectado).

- 🟢 **Q1:** o `index.html` raiz é gerado fora do repositório por processo assistido por IA (Muse) a partir da fonte+assets e enviado via navegador; não há script versionado. A reimplementação deve criar build reproduzível.

🟡 O workflow de `pacotes/` indica que os arquivos de `assets/`, `fonte/`, `fotos-originais/` e `docs/` foram trazidos por zip e commitados automaticamente; esse mecanismo não faz parte da aplicação.

## 6. Dependências de infraestrutura externa (resumo)

| Dependência | Tipo | Criticidade | Fallback conhecido |
|---|---|---|---|
| Google Fonts | CDN de fontes | Visual 🟡 | `system-ui, sans-serif` no CSS |
| WhatsApp (`wa.me`) | Link externo | Funcional (envio do pedido) 🟢 | Nenhum; pedido depende do app do WhatsApp |
| Instagram | Link externo | Social 🟡 | Nenhum |
| Netlify | Hospedagem | Publicação 🟢 | Qualquer hospedagem estática (arquivo único funciona offline) |
| GitHub Actions | CI de extração de pacotes | Operacional 🟡 | Processo manual de descompactação |
