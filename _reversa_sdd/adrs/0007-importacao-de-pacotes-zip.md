# ADR 0007 — Importar pastas via zips em `pacotes/` e GitHub Actions

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commits `0c84c3d`, `88da716`, `6f88442`)
- **Decidido por:** Adriano Santos
- **Confiança:** 🟢 CONFIRMADO (fatos); 🟡 INFERIDO (autoria dos zips)

## Contexto

O app precisava receber de uma só vez pastas com muitos binários (`assets/`, `fonte/`, `fotos-originais/`, `docs/`) que não faziam parte do commit inicial do cardápio. Em vez de commitar cada arquivo manualmente, foi criado um fluxo de transporte por zip. Antes disso, foi adicionado um `.gitignore` de segurança (commit `0c84c3d`) para evitar segredos no repositório.

## Decisão

Enviar os arquivos empacotados como zips na pasta `pacotes/`. Um workflow do GitHub Actions (`.github/workflows/extrair-pacotes.yml`) dispara em `push` para `pacotes/**`, executa `unzip -o` na raiz, apaga `pacotes/` e commita/faz push do resultado como `github-actions[bot]`.

## Evidências

- Commit `0c84c3d`: adiciona `.gitignore` de segurança.
- Commit `88da716`: adiciona `.github/workflows/extrair-pacotes.yml` (23 linhas).
- Workflow: `on: push: paths: ['pacotes/**']`, `permissions: contents: write`, `actions/checkout@v4`, `for z in pacotes/*.zip; do unzip -o "$z" -d .; done`, `rm -rf pacotes`, `git add -A`, commit com bot, `git push`.
- Commit `6f88442`: adiciona `pacotes/assets.zip`, `pacotes/fonte-docs.zip` e `pacotes/fotos-originais.zip`.
- Commit `865a60e` (bot): "Salva todas as pastas do projeto (assets, fonte, fotos-originais, docs)" — 197 arquivos adicionados e os 3 zips removidos.
- Não há `pacotes/` no estado atual (removido pelo workflow).

## Consequências

- 🟢 Pastas grandes e binárias entram no repositório em um único push, extraídas automaticamente; não é preciso descompactar manualmente no repositório.
- 🟡 O histórico Git carrega os zips originais e os arquivos extraídos (duplicação de conteúdo binário no histórico).
- 🟡 O workflow usa `git add -A` e push automático; qualquer push que altere `pacotes/**` pode sobrescrever/adicionar arquivos em qualquer caminho da raiz, sujeito a quem tem permissão de push no repositório.
- 🟡 Não há revisão de PR nem validação de conteúdo dos zips antes do commit automático.
- 🟢 **Q3:** o fluxo foi usado uma única vez na carga inicial (194 arquivos), com zips gerados por ambiente externo de IA e enviados via navegador; não é recorrente. Documentar como carga em massa eventual ou remover.
- 🟢 O workflow não faz build, teste ou deploy; é apenas transporte/extração.
