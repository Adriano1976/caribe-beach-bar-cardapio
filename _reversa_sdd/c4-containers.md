# C4 — Nível 2: Containers

> Gerado pelo **Arquiteto** (Reversa 1.3.7) em 2026-12-17
> Diagrama em `flowchart` Mermaid com semântica C4. Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Diagrama

```mermaid
flowchart LR
    cliente["👤 Cliente"]

    subgraph SISTEMA["Cardápio Online — Sistema"]
        spa["Aplicação Web Estática<br/>Container: HTML + CSS + JS inline<br/>index.html raiz (6,1 MB, imagens base64)"]
        fonte["Fonte de Autoria<br/>Container de manutenção<br/>fonte/index.html + assets/ (133)"]
        dados[("MENU_DATA<br/>Data store embutido<br/>6 categorias · 124 itens")]
        spa --- dados
    end

    github["GitHub + Actions<br/>Repositório, histórico e workflow"]
    netlify["Netlify CDN<br/>Hospedagem estática"]
    whatsapp["WhatsApp<br/>App/site externo"]
    fonts["Google Fonts<br/>CDN externo"]
    instagram["Instagram<br/>Externo"]

    cliente -->|"HTTPS: navegador"| spa
    netlify -->|"Publica e serve o artefato (HTTPS)"| spa
    github -->|"Deploy da branch main"| netlify
    github -->|"Extrai zips de pacotes/ e commita"| fonte
    fonte -->|"Empacotamento externo (IA/Muse; sem script) — Q1"| spa
    spa -->|"Carrega CSS das fontes (HTTPS)"| fonts
    spa -->|"Deep link wa.me com text (URL)"| whatsapp
    cliente -->|"Abre e envia a mensagem no WhatsApp"| whatsapp
    spa -->|"Link externo @caribeachbar"| instagram
```

## Containers e elementos externos

| Elemento | Tipo | Tecnologia | Responsabilidade | Confiança |
|---|---|---|---|---|
| **Aplicação Web Estática** | Container | HTML5, CSS3, JavaScript vanilla; dados e imagens embutidos | Exibir o cardápio, filtrar, abrir detalhe, manter a sacolinha e gerar o deep link do pedido | 🟢 |
| **Fonte de Autoria** | Container de manutenção (não executado em produção) | HTML + CSS + JS inline; 133 arquivos em `assets/` | Servir de base editável ao mantenedor; imagens por caminho | 🟢 |
| **MENU_DATA** | Data store embutido | Array JavaScript literal | Catálogo (categorias, grupos, itens, variantes, fotos) | 🟢 |
| **Netlify CDN** | Container externo | Hospedagem estática; `publish = "."`; headers de cache | Publicar/servir a raiz sem build | 🟢 |
| **GitHub + Actions** | Sistema externo | Git; `.github/workflows/extrair-pacotes.yml`; `actions/checkout@v4` | Versionar, extrair zips de `pacotes/` e commitar | 🟢 |
| **WhatsApp** | Sistema externo | App/site | Receber a mensagem do pedido | 🟢 |
| **Google Fonts** | Sistema externo | CSS CDN | Fornecer as fontes (fallback `system-ui, sans-serif`) | 🟢 |
| **Instagram** | Sistema externo | Link externo | Perfil social da casa | 🟢 |

## Comunicações

| De → Para | Tecnologia | Descrição | Observação | Confiança |
|---|---|---|---|---|
| Cliente → Aplicação Web | HTTPS/HTTP (navegador) | Carrega `index.html` e executa o JS | Todo o estado é local ao navegador | 🟢 |
| Aplicação Web → MENU_DATA | Em memória | Lê o array embutido | Não há banco nem API | 🟢 |
| Aplicação Web → Google Fonts | HTTPS | Requisição de folha de estilo e fontes | Se falhar, o CSS usa fallback | 🟢 |
| Aplicação Web → WhatsApp | Deep link (`wa.me?...&text=`) | Abre a conversa com o pedido | Sem callback/retorno | 🟢 |
| Cliente → WhatsApp | App/site | Envio manual da mensagem | Fora do sistema | 🟡 |
| Mantenedor → GitHub | Git | Edita e faz push | Permissão definida no GitHub | 🟢 |
| GitHub → Netlify | Integração | Deploy da `main` | README descreve o Netlify conectado | 🟢 |
| GitHub Actions → Fonte de Autoria | `unzip` + `git add -A` | Extrai zips e commita arquivos | Workflow com `contents: write` | 🟢 |
| Fonte de Autoria → Aplicação Web | Processo externo (IA/Muse) | Gera o artefato base64/OG | **Q1:** sem script versionado; reimplementação deve criar build | 🟢 (processo) / 🟡 (build) |
| Netlify → Aplicação Web | HTTPS | Serve o artefato publicado | Cache: `/assets/*` 7 dias; `/index.html` revalida | 🟢 |

## Características dos containers

- 🟢 **Runtime:** um único container de execução (a aplicação web estática) dentro do navegador do cliente; nenhum servidor de aplicação, fila, cache de aplicação ou banco de dados.
- 🟢 **Dados:** `MENU_DATA` é um data store embutido no próprio HTML; o carrinho vive em memória no navegador.
- 🟡 **Deploy:** a Netlify publica a raiz inteira (`publish = "."`), o que tende a expor `fonte/`, `fotos-originais/`, `docs/` e `README.md` além do app.
- 🟢 **Variant management:** a fonte (`fonte/index.html` + `assets/`) é a versão editável; o artefato da raiz é a versão publicada.
- 🟢 **Q1:** o processo de empacotamento é externo (IA/Muse), sem script versionado; a reimplementação deve criar build reproduzível.
