# Empacotamento e Publicação, Tarefas de Implementação

> Unit `empacotamento-publicacao` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html`, `fonte/index.html`, `assets/`, `netlify.toml`, workflow, `README.md`, `git log`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 Fonte de autoria (`fonte/index.html`) e `assets/` disponíveis (133 imagens).
- [ ] 🟢 Repositório Git com branch `main` e integração Netlify (README).
- [ ] 🟢 `.gitignore` de segurança aplicado.
- [ ] 🟢 Nenhum banco/schema; nenhuma variável de ambiente na aplicação.
- [x] 🟢 Decisão Q1: o raiz é gerado fora do repositório (IA/Muse) a partir da fonte+assets; a reimplementação deve ter script reproduzível.

## Tarefas

- [ ] **T-01**, Manter `fonte/index.html` e `assets/` como fonte de autoria, com CSS/JS/`MENU_DATA` idênticos ao artefato raiz (exceto src de imagem e OG).
  - Origem no legado: `fonte/index.html`; commit `865a60e`
  - Critério de pronto: diff normalizado sem diferenças; 133 referências a assets existentes.
  - Confiança: 🟢

- [ ] **T-02**, Implementar o script de empacotamento reproduzível do `index.html` raiz a partir de `fonte/index.html` + `assets/` (imagens base64, favicon, OG preservados), substituindo o processo externo atual (Q1).
  - Origem no legado: não existe; evidência do artefato em `4062d0d`/`index.html`
  - Critério de pronto: script/comando reproduzível e documentado; gera o artefato equivalente; validado em CI idealmente.
  - Confiança: 🟢 (requisito Q1) / 🟡 (implementação)

- [ ] **T-03**, Configurar a publicação estática Netlify (`publish="."`, `command=""`) e os headers de cache (`/assets/*` 7 dias; `/index.html` revalidação).
  - Origem no legado: `netlify.toml:3-17`
  - Critério de pronto: deploy por push na branch conectada; headers aplicados.
  - Confiança: 🟢

- [ ] **T-04**, Manter o workflow de importação de `pacotes/` apenas como mecanismo de carga em massa eventual (uso único na carga inicial, Q3), ou removê-lo se a reimplementação tiver escrita direta no repositório.
  - Origem no legado: `.github/workflows/extrair-pacotes.yml:1-23`; commits `88da716`, `6f88442`, `865a60e`
  - Critério de pronto: zips em `pacotes/` são extraídos e commitados; pasta removida; falha tolerada quando não há mudanças.
  - Confiança: 🟢

- [ ] **T-05**, Manter o `.gitignore` de segurança (`.env*`, chaves, credenciais, tokens, artefatos de SO/build).
  - Origem no legado: `.gitignore`; commit `0c84c3d`
  - Critério de pronto: arquivos sensíveis/locais listados; nenhum segredo versionado.
  - Confiança: 🟢

- [ ] **T-06**, Corrigir/atualizar o README para refletir a relação real fonte × artefato base64 e o procedimento de atualização de fotos/preços.
  - Origem no legado: `README.md` ("um único index.html ... com as imagens em assets/"; "colocar a foto em assets/")
  - Critério de pronto: README descreve fonte, artefato, geração/publicação e teste de referência sem contradizer o repositório.
  - Confiança: 🟢 (inconsistência confirmada; correção do README pendente fora do Reversa)

- [ ] **T-07**, Manter os ativos de marca: `og-cover.jpg`, `favicon-logo.png` e favicon embutido no artefato; garantir OG/Twitter no `index.html` raiz.
  - Origem no legado: commits `bbf1dda`, `81073bd`, `c43a4fd`; `index.html:7-20`
  - Critério de pronto: metadados e imagem de capa presentes; favicon no artefato e no fonte.
  - Confiança: 🟢

- [ ] **T-08**, Restringir a publicação ao cardápio, omitindo/bloqueando `fonte/`, `fotos-originais/` e `docs/` (Q4).
  - Origem no legado: `netlify.toml:3-4`
  - Critério de pronto: deploy só publica os arquivos do cardápio; pastas de manutenção não são acessíveis.
  - Confiança: 🟢 (decisão Q4)

- [ ] **T-09**, (Recomendado) Adicionar verificação de equivalência raiz×fonte e checklist de release/testes ao fluxo (CI) (Q1).
  - Origem no legado: não existe
  - Critério de pronto: job de CI validando assets referenciados, diff normalizado e caso de referência.
  - Confiança: 🟢 (requisito Q1) / 🟡 (opcional)

## Tarefas de Teste

- [ ] **TT-01**, Teste do artefato autocontido: abrir `index.html` raiz sem `assets/`; verificar imagens/favicon (134 data URIs).
- [ ] **TT-02**, Teste de referências: todos os `assets/` do fonte existem; nenhum asset sem uso.
- [ ] **TT-03**, Teste de equivalência normalizada raiz×fonte (CSS/JS/dados).
- [ ] **TT-04**, Teste de headers/cache da Netlify (`/assets/*`, `/index.html`).
- [ ] **TT-05**, Teste do workflow com `pacotes/` (execução seca/ambientes de teste).
- [ ] **TT-06**, Teste de Open Graph/favicon no artefato publicado.
- [ ] **TT-07**, Teste de exposição de pastas internas (confirmar/negar intenção).
- [ ] **TT-08**, Teste do caso de referência do README (R$ 169,00) no artefato publicado.
- [ ] **TT-09**, Teste do build (quando existir) gerando artefato igual ao versionado.

## Tarefas de Migração de Dados

- 🟢 Não aplicável: sem banco/migração. A importação de `fonte/`/`assets/` já ocorreu via zips (commit `865a60e`).

## Ordem Sugerida

1. T-01 e T-03 (base de fonte/deploy).
2. T-02 e T-06 (build ausente e documentação) — bloqueiam manutenção confiável.
3. T-04, T-05, T-07 e T-08 (CI, segurança, ativos, exposição).
4. T-09 e TT-01..TT-09 (CI/checklist e testes).

## Lacunas Pendentes (🔴)

- 🟢 **Q1:** processo atual confirmado (externo, IA/Muse); reimplementação requer script reproduzível. 🟢 **Q4:** publicar apenas o cardápio; README a corrigir.
- 🟢 **Q3:** fluxo de `pacotes/` foi uso único na carga inicial; documentar como carga eventual ou remover.
- 🟡 `publish = "."` pode expor pastas internas.
- 🟢 Workflow com `contents: write`/`git add -A` e histórico com zips binários.
- 🟡 Sem testes automatizados/CI de qualidade ou checklist de release.
