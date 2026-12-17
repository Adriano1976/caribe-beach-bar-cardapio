# ADR 0001 — Aplicação estática de arquivo único, sem build, servidor ou banco

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commit `4062d0d`)
- **Decidido por:** Adriano Santos (autor do commit)
- **Confiança:** 🟢 CONFIRMADO

## Contexto

O Caribe Beach Bar precisava de um cardápio digital acessível pelo celular do cliente, com fotos, descrições, preços e a montagem de um pedido. O repositório foi iniciado por um único autor em 2026-12-15, com o `README.md` inicial (`29c9252`) e, logo em seguida, o site completo (`4062d0d`). Não há infraestrutura de servidor, banco ou time de backend no projeto.

## Decisão

Construir o produto como uma **página estática** em HTML, CSS e JavaScript puro, em um único `index.html` autocontido, **sem servidor, sem banco de dados, sem etapa de build e sem gerenciador de pacotes**. Publicar a raiz do repositório via Netlify com `command = ""` e `publish = "."`.

## Evidências

- `README.md`: "Página estática em um único `index.html` (HTML, CSS e JavaScript), com as imagens em `assets/`. Sem servidor, sem banco de dados e sem etapa de build".
- `netlify.toml`: `publish = "."` e `command = ""`.
- Ausência de `package.json`, lockfiles, bundler, `Dockerfile` e dependências de servidor.
- Commit `4062d0d` adicionou `index.html`, `netlify.toml` e o README do produto; o `index.html` já vinha com 134 imagens embutidas em base64.
- O código confirma: não há `fetch`, `XMLHttpRequest`, `localStorage`, `sessionStorage`, service worker, `try`/`catch` ou backend.

## Consequências

- 🟢 Publicação simples e barata: a pasta pode ser servida por qualquer hospedagem estática; a Netlify só copia os arquivos.
- 🟢 Nenhuma infraestrutura para manter, escalar ou proteger; não há superfície de API.
- 🟢 No legado, todo estado é volátil: a sacolinha vive em memória e recarregar a página esvazia o pedido (`class Cart`). **Q5** definiu persistência local da sacolinha em `localStorage` na reimplementação.
- 🟢 Não há validação, persistência nem consulta de pedidos no servidor; o pedido termina no deep link do WhatsApp.
- 🟢 Alterar conteúdo exige editar o HTML e republicar; o mantenedor precisa de acesso ao repositório.
- 🟢 Regras de negócio (quantidade, gin, preço) rodam no cliente e podem ser inspecionadas no HTML; não constituem controle de segurança.
- 🟡 O peso do `index.html` (6,1 MB) vira custo de carregamento inicial.
