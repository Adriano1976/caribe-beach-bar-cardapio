# Fluxograma — Módulo `empacotamento-publicacao`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código), `netlify.toml`, `.github/workflows/extrair-pacotes.yml`, `README.md`, `git log`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Relação entre a fonte de autoria (`fonte/index.html` + `assets/`) e o artefato publicado (`index.html` raiz com imagens embutidas), além da publicação Netlify e do fluxo de extração de pacotes no GitHub Actions.

## Fluxo macro

```mermaid
flowchart TD
    A["Fonte: fonte/index.html + assets/ (133 imagens)"] --> B["Processo de empacotamento externo (IA/Muse; sem script) — Q1"]
    B --> C["index.html raiz: 6,1 MB, 134 data:image/, favicon base64, 10 linhas Open Graph"]
    C --> D["Netlify: publish='.' e command=''"]
    D --> E["Site publicado na raiz"]
    F["Push em pacotes/**"] --> G["GitHub Actions: actions/checkout@v4"]
    G --> H["unzip -o pacotes/*.zip -d ."]
    H --> I["rm -rf pacotes"]
    I --> J["git add -A; git commit; git push"]
    J --> K["assets/, fonte/, fotos-originais/, docs/ entram no repositório"]
```

## Evidências de equivalência 🟢

| Verificação | Resultado |
|---|---|
| CSS inline do `index.html` raiz vs. `fonte/index.html` | idêntico (comparação textual) |
| JavaScript inline (incluindo `MENU_DATA`, ignorando `src` das imagens) | idêntico |
| Documento inteiro normalizado, remover as 10 linhas de Open Graph da raiz | idêntico |
| Dados `MENU_DATA` (sem `src`) | 0 diferenças |
| Referências a `assets/` no fonte | 133 referências; 133 arquivos em `assets/`; nenhuma faltante e nenhum asset não utilizado |
| Imagens embutidas no `index.html` raiz | 134 ocorrências de `data:image/` (133 imagens + favicon repetido em `icon` e `apple-touch-icon`) |
| Commit inicial `4062d0d` | `index.html` já tinha 5.972.971 caracteres e 134 imagens base64 |
| Commit `865a60e` | adicionou `assets/`, `fonte/`, `fotos-originais/`, `docs/` (197 arquivos) |
| Commits `bbf1dda`, `81073bd`, `c43a4fd` | Open Graph, favicon/logo e capa do Open Graph |

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| O `index.html` raiz é o artefato da aplicação; o `fonte/index.html` é a cópia de autoria com caminhos `assets/`. | raiz; `fonte/index.html` | 🟢 |
| O artefato raiz embute todas as imagens em base64 e o favicon; não depende de `assets/` para as imagens. | index.html; 134 `data:image/` | 🟢 |
| O `index.html` raiz contém metadados Open Graph (`og:*`, `twitter:card`) ausentes no fonte. | L11–L20 | 🟢 |
| O CSS, o JavaScript e os dados são iguais entre os dois arquivos; qualquer alteração precisa ser replicada nos dois. | comparação programática | 🟢 |
| Processo atual externo (IA/Muse), sem script de build que gere o artefato | Q1 (usuário); `netlify.toml` `command = ""` | 🟢 (processo) / 🟡 (build reproduzível a implementar) |
| A Netlify publica a raiz do repositório (`publish = "."`) sem comando de build. | netlify.toml L3–L5 | 🟢 |
| Cache: `/assets/*` por 7 dias (`max-age=604800`); `/index.html` revalida sempre (`max-age=0, must-revalidate`). | netlify.toml L9–L17 | 🟢 |
| O workflow só dispara quando há push em `pacotes/**`; descompacta zips na raiz, apaga `pacotes/` e commita tudo com `git add -A`. | workflow L1–L23 | 🟢 |
| O workflow usa `contents: write` e `actions/checkout@v4`. | workflow L6–L12 | 🟢 |
| `publish = "."` tende a publicar também `fonte/`, `fotos-originais/`, `docs/` e `README.md`; confirmar se é intencional. | netlify.toml; estrutura do repo | 🟡 INFERIDO |
| Os arquivos `fotos-originais/`, `docs/informacoes-coletadas.md`, `favicon-logo.png` e `fonte/icon.webp` não são consumidos pela aplicação. | ausência de referências no HTML | 🟢 |
| Processo de geração: externo (IA/Muse) a partir de fonte+assets; sem script versionado; reimplementação deve criar build reproduzível | Q1 (usuário); commits 4062d0d/865a60e | 🟢 (processo) / 🟡 (reprodução) |

## Funções e métodos relevantes

Não há função JavaScript específica de empacotamento. O módulo é composto de:

| Artefato | Papel |
|---|---|
| `index.html` (raiz) | artefato servido/publicado |
| `fonte/index.html` | fonte de autoria |
| `assets/` | imagens referenciadas pelo fonte |
| `netlify.toml` | publicação e cache |
| `.github/workflows/extrair-pacotes.yml` | CI de extração de pacotes |
| `README.md` | instruções de manutenção e teste de referência |
| `og-cover.jpg`, `favicon-logo.png` | imagens de compartilhamento/marca |
