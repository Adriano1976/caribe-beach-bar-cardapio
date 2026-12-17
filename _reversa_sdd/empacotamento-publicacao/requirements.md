# Empacotamento e Publicação

> Unit `empacotamento-publicacao` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html`, `fonte/index.html`, `assets/`, `netlify.toml`, `.github/workflows/extrair-pacotes.yml`, `README.md`, `git log`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 Define como o site é montado, versionado e publicado: um **artefato publicado** (`index.html` raiz) autocontido, com as imagens/favicon embutidos em base64 e metadados Open Graph; uma **fonte de autoria** (`fonte/index.html` + `assets/`) com o mesmo CSS/JS/dados e imagens por caminho; publicação estática Netlify sem build; importação de pastas por zips em `pacotes/` via GitHub Actions. O processo de geração do artefato base64 **não está versionado** (lacuna crítica).

## Responsabilidades

- 🟢 Manter o artefato publicado autocontido e equivalente à fonte.
- 🟢 Definir a publicação estática (raiz, sem build) e os cabeçalhos de cache.
- 🟢 Documentar/automatizar a importação de pastas via zips (workflow).
- 🟢 Preservar identidade de compartilhamento (Open Graph/favicon) no artefato raiz.
- 🟢 Manter o README alinhado ao processo real.

## Regras de Negócio

- 🟢 **BR-41:** alterar preço/item exige editar os dados no HTML (preços em centavos) e republicar.
- 🟢 **BR-42:** a publicação é feita por push na branch `main`; o Netlify publica a raiz sem build.
- 🟢 **BR-43:** o workflow de pacotes descompacta zips em `pacotes/` e commita `assets/`, `fonte/`, `fotos-originais/` e `docs/` no repositório.
- 🟢 **BR-44:** o README descreve o site como "um único `index.html` ... com as imagens em `assets/`", mas o artefato publicado embute as imagens em base64; o `fonte/index.html` é que referencia `assets/`.
- 🟢 **BR-45:** o README orienta "colocar a foto em `assets/`" para atualizar; com o processo confirmado em Q1 (build a partir de fonte+assets), a orientação só se completa se o build for executado; corrigir o README para explicar a origem/artefato.
- 🟢 **BR-46:** a nota da categoria Drinks repete o texto fixo "R$ 5,00"; alterar `CONFIG.ginExtraCents` não atualiza a nota.
- 🟢 O `index.html` raiz tem 134 ocorrências de `data:image/` (133 imagens + favicon duplicado) e 10 linhas de Open Graph ausentes no fonte.
- 🟢 O CSS, o JavaScript e `MENU_DATA` são idênticos entre raiz e fonte (verificado programaticamente).
- 🟢 O `netlify.toml` define `publish = "."`, `command = ""` e cache: `/assets/*` 7 dias; `/index.html` revalida sempre.
- 🟢 O workflow dispara em push de `pacotes/**`, usa `contents: write`, `actions/checkout@v4`, `unzip -o`, remove `pacotes/`, commita e faz push.
- 🟢 O primeiro commit do app (`4062d0d`) já tinha o `index.html` com 134 imagens em base64; a fonte (`fonte/index.html`) entrou no commit `865a60e` via zips.
- 🟢 **Q1 (2026-12-17):** o `index.html` raiz é gerado fora do repositório, por processo assistido por IA (Muse) a partir de `fonte/index.html` + `assets/`, com imagens base64/favicon/OG, e enviado via navegador; não há script versionado. Para a reimplementação: criar script reproduzível; `fonte/` é a origem e o raiz, artefato gerado.
- 🟢 **Q3 (2026-12-17):** o fluxo `pacotes/` foi usado uma única vez na carga inicial (194 arquivos, zips gerados em ambiente externo de IA e enviados via navegador); não é recorrente. Manter documentado como carga em massa eventual ou remover na reimplementação.
- 🟢 **Q4 (2026-12-17):** publicar apenas o cardápio (raiz com `index.html`, `og-cover.jpg`, `favicon-logo.png`); restringir a pasta de saída ou bloquear por redirects/headers as pastas de manutenção (`fonte/`, `fotos-originais/`, `docs/`); o repositório permanece público como arquivo do projeto.
- 🟡 `publish = "."` tende a expor também `fonte/`, `fotos-originais/`, `docs/` e `README.md` na hospedagem.

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Manter no repositório a fonte de autoria (`fonte/index.html` + `assets/`) com o mesmo CSS, JS e dados do artefato. | Must | 🟢 | Diff normalizado (sem OG e sem src) não aponta diferenças; 133 assets referenciados e existentes. |
| RF-02 | Publicar `index.html` raiz autocontido, com imagens e favicon embutidos em base64. | Must | 🟢 | Abrir a raiz sem `assets/` exibe o cardápio; 134 `data:image/`. |
| RF-03 | Incluir no artefato raiz os metadados Open Graph/Twitter e a imagem de compartilhamento. | Should | 🟢 | Página contém `og:title/description/image/url` e `twitter:card`; imagem og-cover.jpg?v=3 referenciada. |
| RF-04 | Publicar a raiz do repositório sem comando de build (Netlify `publish="."`, `command=""`). | Must | 🟢 | Configuração presente no `netlify.toml`; deploy ocorre por push na `main`. |
| RF-05 | Aplicar cache de 7 dias em `/assets/*` e revalidação em `/index.html`. | Should | 🟢 | Headers declarados e aplicados pelo Netlify. |
| RF-06 | Extrair zips de `pacotes/**` para a raiz, remover `pacotes/` e commitar/push automático. | Should | 🟢 | Workflow executa unzip, rm, git add/commit/push; permissão contents:write. |
| RF-07 | Documentar manutenção e publicação no README. | Should | 🟢 | README descreve edição de preços, troca de WhatsApp e publicação. |
| RF-08 | Preservar a identidade de compartilhamento (favicon e capa) entre versões. | Should | 🟢 | Favicon embutido na raiz/`assets/favicon.png` no fonte; og-cover presente. |
| RF-09 | Versionar o histórico de mudanças em Git (branch `main`). | Must | 🟢 | Repositório com commits do app; `main` remota. |
| RF-10 | Gerar o artefato base64 por script reproduzível na reimplementação (fonte como origem; raiz como artefato gerado). | Must | 🟢 (Q1) | Executar o script a partir de `fonte/index.html` + `assets/` gera um artefato equivalente, com imagens base64, favicon e OG. |
| RF-11 | Publicar apenas o cardápio; omitir ou bloquear as pastas de manutenção (`fonte/`, `fotos-originais/`, `docs/`). | Must | 🟢 (Q4) | O deploy só expõe os arquivos do cardápio; pastas de manutenção não são servidas. |
| RF-12 | Impedir segredos no repositório (`.gitignore`). | Must | 🟢 | `.gitignore` cobre `.env*`, chaves, credenciais, tokens, etc. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência | Confiança |
|---|---|---|---|
| Portabilidade | Publicação estática sem servidor; qualquer hospedagem serve o artefato. | `README.md`; `netlify.toml`; ausência de build | 🟢 |
| Desempenho | HTML de 6,1 MB com 134 imagens base64; cache de assets externos por 7 dias; index revalida. | `index.html`; `netlify.toml` L9–L17 | 🟢 |
| Disponibilidade | Deploy automático por push na `main`; sem monitoramento/healthcheck. | README; `netlify.toml` | 🟢 |
| Segurança | Sem segredos no repositório (`.gitignore`); workflow com `contents: write` e auto-commit. | `.gitignore`; workflow L6–L23 | 🟢 |
| Manutenibilidade | Duas cópias do código (raiz/fonte) precisam ser sincronizadas manualmente; sem build. | comparação raiz×fonte | 🟢 |
| Observabilidade | Nenhum log de deploy/build/teste no repositório; sem testes. | ausência de arquivos de teste/log | 🟢 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: artefato autocontido
Dado o index.html raiz sem a pasta assets ao lado
Quando o arquivo é aberto no navegador
Então o cardápio é exibido com fotos e favicon (134 data URIs de imagem)

🟢 Cenário: equivalência fonte × artefato
Dado fonte/index.html e index.html raiz
Quando o CSS, o JS e o MENU_DATA são comparados (ignorando src de imagem e linhas de OG)
Então não há diferenças e todos os 133 assets referenciados existem

🟢 Cenário: publicação sem build
Dado o push na branch main
Quando o Netlify executa o deploy
Então publica a raiz sem comando de build

🟢 Cenário: cache
Dado uma requisição a /assets/*
Então o header Cache-Control é "public, max-age=604800"
E para /index.html é "public, max-age=0, must-revalidate"

🟢 Cenário: importação de pacotes
Dado um push com arquivos em pacotes/*.zip
Quando o workflow roda
Então os zips são extraídos na raiz, pacotes/ é removido e o bot commita e faz push

🟢 Cenário: pré-visualização social
Dado o index.html raiz publicado
Quando o link é compartilhado em app com suporte a Open Graph
Então título, descrição e imagem og-cover.jpg?v=3 são apresentados

🟢 Cenário: build reproduzível (Q1)
Dado fonte/index.html e assets/ atualizados
Quando o script de empacotamento é executado
Então é gerado um index.html com imagens embutidas, favicon e metadados Open Graph
E a raiz não é editada manualmente sem refletir na fonte

🟢 Cenário: publicação restrita (Q4)
Dado o deploy configurado
Quando alguém solicita /fonte/index.html ou /fotos-originais/
Então esses conteúdos não são servidos
E apenas os arquivos do cardápio ficam públicos
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Fonte e artefato equivalentes | Must | Consistência do produto |
| Artefato base64 autocontido | Must | Comportamento publicado atual |
| Deploy estático sem build | Must | Modelo de operação |
| Workflow de pacotes | Should | Carga histórica de mídias/fonte |
| Open Graph/favicon | Should | Compartilhamento |
| Cache de assets | Should | Desempenho |
| `.gitignore` de segredos | Must | Proteção básica |
| Geração reproduzível do artefato (Q1) | Must | Requisito confirmado; implementar script na reimplementação |
| Restringir pastas internas (Q4) | Must | Decisão confirmada: publicar só o cardápio |

## Rastreabilidade de Código e Artefatos

| Arquivo | Papel | Cobertura |
|---|---|---|
| `index.html` | Artefato publicado (base64, OG, favicon) | 🟢 |
| `fonte/index.html` | Fonte de autoria (assets por caminho) | 🟢 |
| `assets/` | 133 imagens referenciadas pelo fonte | 🟢 |
| `netlify.toml` | Publish/cache | 🟢 |
| `.github/workflows/extrair-pacotes.yml` | Extração de zips/auto-commit | 🟢 |
| `README.md` | Instruções de manutenção/publicação | 🟢 |
| `fotos-originais/`, `docs/` | Material de origem/pesquisa, não consumido pelo app | 🟢 |
| `git log` | Histórico de decisões (commits 4062d0d, 865a60e, etc.) | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q1:** processo atual externo (IA/Muse) + upload; reimplementação deve ter script reproduzível. 🟢 **Q4:** publicar apenas o cardápio; README ainda precisa ser corrigido (BR-44/BR-45).
- 🟢 **Q3:** fluxo de `pacotes/` usado uma única vez na carga inicial; documentar como carga em massa eventual ou remover.
- 🟡 `publish = "."` pode expor pastas internas.
- 🟢 Workflow com `contents: write`, `git add -A`; histórico contém zips binários.
- 🟢 Tamanho do HTML (6,1 MB) e peso das imagens embutidas.
- 🟡 Sem testes automatizados nem checks de equivalência raiz×fonte.
