# ADR 0005 — Publicar um artefato autocontido (imagens em base64) e manter a fonte com `assets/`

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commit `4062d0d`), complementada em 2026-12-16 (commit `865a60e`)
- **Decidido por:** Adriano Santos (com extração automatizada via GitHub Actions)
- **Confiança:** 🟢 para os fatos; 🟢 para o processo (Q1); 🟡 para a reprodução/build

## Contexto

O primeiro commit do app (`4062d0d`) já continha um `index.html` com **5.972.971 caracteres** e **134 imagens embutidas em base64**, enquanto o `README.md` descrevia "um único `index.html` ... com as imagens em `assets/`". No dia seguinte, as pastas `assets/`, `fonte/`, `fotos-originais/` e `docs/` foram adicionadas por um commit do bot (`865a60e`), a partir de zips enviados em `pacotes/` (`6f88442`). O `fonte/index.html` é uma cópia de autoria que referencia `assets/` por caminho.

## Decisão

Manter **dois artefatos equivalentes**:

1. `index.html` (raiz): artefato **publicado**, autocontido, com as 133 imagens + favicon em base64 (134 `data:image/`), metadados Open Graph e favicon embutido.
2. `fonte/index.html` + `assets/` (133 arquivos): **fonte de autoria**, com CSS, JavaScript e `MENU_DATA` idênticos, mas imagens referenciadas por caminho.

O artefato publicado é o que a Netlify serve (`publish = "."`); a fonte vive no repositório para edição/consulta.

## Evidências

- Commit `4062d0d`: `index.html` com 5.972.971 caracteres e 134 `data:image/`; nenhuma referência a `assets/`.
- Commit `6f88442`: adiciona `pacotes/assets.zip`, `pacotes/fonte-docs.zip` e `pacotes/fotos-originais.zip`.
- Commit `865a60e`: bot remove os zips e adiciona 197 arquivos (`assets/`, `fonte/`, `fotos-originais/`, `docs/`), incluindo `fonte/index.html` (116.870 caracteres, 134 referências a `assets/`).
- Comparação programática: CSS, JavaScript e documento normalizado (ignorando `src` de imagem e as 10 linhas de Open Graph) são equivalentes entre raiz e fonte; 0 diferenças em `MENU_DATA`.
- `netlify.toml`: publica a raiz; `README.md` diz "um único `index.html`".

## Consequências

- 🟢 O arquivo publicado funciona sozinho, sem depender de `assets/` para renderizar as imagens; facilita portabilidade e publicação.
- 🟢 O repositório mantém a fonte com caminhos legíveis para edição e reempacotamento.
- 🟡 Duas cópias do mesmo código precisam ser sincronizadas manualmente; há risco de divergência entre raiz e fonte.
- 🟢 **Q1:** o `index.html` raiz é gerado fora do repositório por processo assistido por IA (Muse), a partir de fonte+assets, e enviado via navegador; não há script versionado. A reimplementação deve criar build reproduzível.
- 🟡 O `README.md` orienta editar o `index.html` e "colocar a foto em `assets/`"; com o processo Q1, a orientação só se completa se o build for executado; corrigir o README.
- 🟡 O `index.html` de 6,1 MB carrega o catálogo e todas as imagens no primeiro acesso; `loading="lazy"` ajuda apenas na decodificação/exibição das fotos, não no download do HTML.
- 🟡 O favicon é duplicado no artefato raiz (`icon` e `apple-touch-icon`), totalizando 134 data URIs em vez de 133.
- 🟢 `assets/` e `fonte/` foram importados via zips (ADR 0007), não criados por um build.
