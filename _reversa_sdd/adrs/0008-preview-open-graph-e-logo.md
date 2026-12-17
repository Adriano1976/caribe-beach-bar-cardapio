# ADR 0008 — Adicionar prévia de compartilhamento (Open Graph) e identidade do ícone

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-16 (commits `bbf1dda`, `81073bd`, `c43a4fd`)
- **Decidido por:** Adriano Santos
- **Confiança:** 🟢 para a decisão; 🟡 para efeitos de cache nas redes

## Contexto

O link do cardápio é compartilhado em conversas de WhatsApp/redes. Sem metadados, o compartilhamento não mostrava título/imagem. O ícone original (base64 inline) também não correspondia à marca do restaurante. O `README.md` identifica o projeto também pelo projeto Netlify `menu-caribe-beach-bar`.

## Decisão

1. Incluir metadados **Open Graph** e Twitter Card no `index.html` raiz, apontando para `https://caribe-beach-bar-cardapio.netlify.app/` e para `og-cover.jpg?v=3` (1200×630).
2. Criar/substituir a imagem de capa `og-cover.jpg` e trocar o ícone pela logo do restaurante (`favicon-logo.png`), com ajuste visual do logo dentro de um círculo na capa.

## Evidências

- Commit `bbf1dda`: "Adiciona prévia de compartilhamento (Open Graph) para WhatsApp" (2 files, +10 linhas: `index.html`, `og-cover.jpg`).
- Commit `81073bd`: "Troca o ícone pela logo do restaurante" (adiciona `favicon-logo.png` e altera `index.html` e `og-cover.jpg`).
- Commit `c43a4fd`: "Logo dentro do círculo na capa da prévia do WhatsApp" (altera `index.html` e `og-cover.jpg`).
- `index.html` L11–L20: `og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:image`, `og:image:width`, `og:image:height`, `og:locale`, `twitter:card`.
- `fonte/index.html` não tem os metadados OG; usa `assets/favicon.png`.
- `index.html` raiz tem favicon embutido em base64 (L7–L8).

## Consequências

- 🟢 Compartilhamentos passam a exibir título, descrição e imagem de capa; o favicon exibe a logo da casa.
- 🟢 A prévia fica restrita ao artefato raiz; o `fonte/index.html` não a contém, então qualquer geração do raiz deve preservar as 10 linhas de OG.
- 🟡 A URL e o caminho da imagem estão **fixos** no HTML (domínio Netlify e `?v=3`); mudança de domínio exige editar o HTML.
- 🟡 Redes sociais/WhatsApp podem cachear a prévia; alterações na capa podem exigir novo parâmetro de versão (`?v=4`) e/ou nova exposição do link.
- 🟡 `og-cover.jpg`, `favicon-logo.png` e o favicon base64 precisam ser atualizados em conjunto; o fluxo de geração não é automatizado.
- 🟢 A imagem de capa tem dimensões declaradas 1200×630, adequadas ao formato de preview.
