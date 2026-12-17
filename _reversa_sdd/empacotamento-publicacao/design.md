# Empacotamento e Publicação, Design Técnico

> Unit `empacotamento-publicacao` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html`, `fonte/index.html`, `assets/`, `netlify.toml`, `.github/workflows/extrair-pacotes.yml`, `README.md`, `git log`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

🟢 Não há API/função de aplicação nesta unit; as interfaces são artefatos e configurações.

| Artefato/config | Papel | Detalhes | Confiança |
|---|---|---|---|
| `index.html` (raiz) | Artefato publicado autocontido | 2.946 linhas; ~6,1 MB; 134 `data:image/`; OG/Twitter (L11–L20); favicon base64 (L7–L8); CSS/JS/dados inline | 🟢 |
| `fonte/index.html` | Fonte de autoria | 2.936 linhas; 134 referências a `assets/`; sem OG; favicon via `assets/favicon.png`; CSS/JS/dados idênticos à raiz | 🟢 |
| `assets/` | Imagens da fonte | 133 arquivos (127 webp, 4 jpg, 1 jpeg, 1 png); todos referenciados; nenhum faltante | 🟢 |
| `netlify.toml` | Configuração de publicação | `publish="."`, `command=""`; cache `/assets/*` 7 dias; `/index.html` revalida | 🟢 |
| `.github/workflows/extrair-pacotes.yml` | Importação de pacotes | Dispara em push de `pacotes/**`; `unzip -o` na raiz; `rm -rf pacotes`; `git add -A`; commit/push | 🟢 |
| `README.md` | Documentação operacional | Instruções de edição/publicação e teste de referência | 🟢 |
| `og-cover.jpg` | Imagem Open Graph | Referenciada no artefato raiz com `?v=3` | 🟢 |
| `fotos-originais/`, `docs/` | Material de origem/pesquisa | Não consumidos pelo app | 🟢 |
| `.gitignore` | Proteção do repositório | Segredos/credenciais e local | 🟢 |

## Fluxo Principal (autoria e publicação)

1. 🟢 O mantenedor edita a fonte (`fonte/index.html` e `assets/`) conforme README (teoricamente), ou o artefato raiz diretamente.
2. 🟢 **Q1 (confirmado em 2026-12-17):** o `index.html` raiz é gerado fora do repositório por processo assistido por IA (Muse), a partir de `fonte/index.html` + `assets/`, com imagens base64/favicon/OG, e enviado via navegador; não há script versionado. Na reimplementação, criar um script de empacotamento reproduzível.
3. 🟢 O artefato raiz resultante contém o CSS/JS/dados idênticos à fonte, mas com 134 imagens em base64, OG e favicon embutido.
4. 🟢 O mantenedor faz commit/push na branch `main`.
5. 🟢 O Netlify (conectado ao repositório) publica a raiz sem build (`publish = "."`, `command = ""`) (README; `netlify.toml`).
6. 🟢 A Netlify serve `index.html` com revalidação e `/assets/*` com cache de 7 dias; o cliente navega no artefato raiz.
7. 🟢 Para o histórico: o primeiro commit do app (`4062d0d`) já trazia o `index.html` com 5.972.971 caracteres e 134 imagens base64; a fonte e `assets/` entraram no commit `865a60e` (bot) a partir dos zips `pacotes/assets.zip`, `pacotes/fonte-docs.zip` e `pacotes/fotos-originais.zip` (`6f88442`).

## Fluxo Alternativo (importação de pacotes)

1. 🟢 Um push que altera `pacotes/**` dispara o workflow (`on: push paths: ['pacotes/**']`).
2. 🟢 O workflow faz checkout (`actions/checkout@v4`), executa `for z in pacotes/*.zip; do unzip -o "$z" -d .; done`, remove `pacotes/` e roda `git add -A`.
3. 🟢 Commita como `github-actions[bot]` e faz `git push`; o commit `865a60e` resultante adicionou 197 arquivos (`assets/`, `fonte/`, `fotos-originais/`, `docs/`).
4. 🟢 O workflow tem `permissions: contents: write`; não faz build, teste ou deploy.
5. 🟡 Se não houver alteração para commitar, o comando usa `|| echo "nada para commitar"` (evita falha do job).

## Fluxos Alternativos / Configuração

- 🟢 **Cache:** `/assets/*` `Cache-Control: public, max-age=604800`; `/index.html` `public, max-age=0, must-revalidate`.
- 🟢 **Deploy:** a Netlify publica a raiz do repositório; não há etapa de build (o HTML já é o artefato).
- 🟡 **Exposição:** com `publish = "."`, `fonte/`, `fotos-originais/`, `docs/` e `README.md` podem ser servidos como arquivos estáticos.
- 🟢 **Segredos:** `.gitignore` foi adicionado em `0c84c3d`; não há segredos no repositório.
- 🟢 **Open Graph/favicon:** adicionados/ajustados em `bbf1dda`, `81073bd`, `c43a4fd`.
- 🟢 **Q1:** a atualização de fotos deve ser feita na fonte (`assets/` + `fonte/index.html`) e seguida do empacotamento; o legado faz o empacotamento em ambiente externo (IA/Muse) e envia o raiz via navegador.

## Dependências

- 🟢 `fonte/index.html` + `assets/` (conteúdo de autoria) e `index.html` raiz (artefato).
- 🟢 `netlify.toml` (publicação/cache) e integração Netlify–GitHub.
- 🟢 GitHub (repositório, branch `main`, Actions) e `.github/workflows/extrair-pacotes.yml`.
- 🟢 `README.md`, `og-cover.jpg`, `favicon-logo.png`, `fonte/icon.webp`.
- 🟢 Git (histórico); sem banco/API/servidor de build.

## Decisões de Design Identificadas

| Decisão | Evidência | Confiança |
|---|---|---|
| Publicar um artefato-base64 autocontido em vez de depender de `assets/` em runtime | `4062d0d` (index com 134 data URIs); `index.html` raiz | 🟢 |
| Manter fonte com imagens por caminho (edição legível) | `865a60e`; `fonte/index.html` com 134 refs a `assets/` | 🟢 |
| Publicar a raiz sem build na Netlify | `netlify.toml` | 🟢 |
| Importar pastas via zips e GitHub Actions | `88da716`, `6f88442`, `865a60e`; workflow | 🟢 |
| Adicionar Open Graph e favicon/logo | `bbf1dda`, `81073bd`, `c43a4fd`; L7–L20 | 🟢 |
| `.gitignore` de segurança | `0c84c3d`; `.gitignore` | 🟢 |
| Gerar o artefato raiz fora do repositório (IA/Muse) e enviá-lo via navegador (Q1) | `4062d0d`; Q1 | 🟢 (processo confirmado); reimplementação deve ter script |

## Estado Interno

- 🟢 Sem estado de aplicação nesta unit; o "estado" são os arquivos versionados, o histórico Git e a configuração de deploy/cache.
- 🟢 A raiz e a fonte devem permanecer equivalentes; não há teste/check automático de equivalência.
- 🟢 `pacotes/` não existe no estado atual (removido pelo workflow); os zips permanecem no histórico Git.
- 🟡 O deploy não registra build/validação no repositório; o checklist de publicação é manual/inexistente.

## Observabilidade

- 🟢 Nenhum log de deploy/build/teste versionado; sem monitoramento de disponibilidade/erros.
- 🟢 O histórico Git é a única trilha de mudanças (autor, data, mensagem).
- 🟢 O README contém um caso de teste manual de referência (R$ 169,00), não automatizado.

## Riscos e Lacunas

- 🟢 **Q1:** o processo atual é externo (IA/Muse) e não versionado; a reimplementação deve criar script reproduzível e verificação raiz×fonte.
- 🟢 **Q1/Q8:** o README precisa ser corrigido (imagens/build; gin "some"); correção fora do escopo de edição do Reversa (`allowLegacyEdits=false`).
- 🟡 `publish = "."` pode expor pastas internas; validar intenção.
- 🟢 Workflow com `git add -A`/`contents: write` e histórico contendo zips binários; risco de sobrescrita ampla.
- 🟢 **Q3:** fluxo de `pacotes/` usado uma única vez na carga inicial; documentar como carga em massa eventual ou remover.
- 🟢 Tamanho do artefato (6,1 MB) e peso das imagens embutidas.
- 🟡 Sem testes automatizados, CI de qualidade ou checklist de release.
- 🟢 Cache de `/assets/*` de 7 dias pode atrasar atualização de imagens se o caminho não mudar.
