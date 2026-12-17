# Perguntas para Validação — caribe-beach-bar-cardapio

> Gerado pelo **Revisor** (Reversa 1.3.7) em 2026-12-17
> Responda cada pergunta e me avise; as respostas serão processadas nas specs e nas reclassificações.
> Modo de resposta: **chat** (`answer_mode = chat`).

---

## Pergunta 1

**Contexto:** `empacotamento-publicacao` / ADR 0005 — o `index.html` raiz já contém 134 imagens em base64, favicon embutido e metadados Open Graph, enquanto `fonte/index.html` + `assets/` têm o mesmo código com imagens por caminho.
**Spec afetada:** [`_reversa_sdd/empacotamento-publicacao/requirements.md`, `_reversa_sdd/empacotamento-publicacao/tasks.md`, `_reversa_sdd/empacotamento-publicacao/design.md`]
**Pergunta:** Como o `index.html` raiz é gerado a partir da fonte e dos assets? Existe um script/ferramenta fora do repositório (manual, editor, gerador de pacote) ou o processo precisa ser definido agora?
**Impacto:** Define se a reimplementação precisa de uma etapa de build/empacotamento reproduzível e como sincronizar raiz × fonte.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** O `index.html` raiz é gerado fora do repositório, por processo assistido por IA (Muse) em ambiente externo: parte-se de `fonte/index.html` + `assets/`, embutem-se as imagens em base64 (WebP), o favicon e os metadados Open Graph, e o arquivo resultante é enviado ao repositório (upload via navegador). Não há script de build versionado. Para a reimplementação, recomenda-se criar uma etapa de empacotamento reproduzível (script que gere a raiz a partir de fonte+assets) e tratar `fonte/` como origem, raiz como artefato gerado — nunca editar a raiz manualmente sem refletir na fonte.

---

## Pergunta 2

**Contexto:** `catalogo` — os 124 itens, preços, variantes e fotos existem apenas em `MENU_DATA` dentro do HTML; não há planilha/PDF/sistema no repositório.
**Spec afetada:** [`_reversa_sdd/catalogo/requirements.md`, `_reversa_sdd/catalogo/design.md`, `_reversa_sdd/catalogo/tasks.md`]
**Pergunta:** Qual é a fonte autoritativa do cardápio (planilha, PDF, sistema da casa, outro)? Quem atualiza preços/itens/fotos e como?
**Impacto:** Define requisitos de manutenção, validação e eventual importação de dados; sem isso a edição continua sendo manual no HTML.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** A fonte autoritativa atual é a transcrição do cardápio físico fornecida pelo proprietário/desenvolvedor em 2026-12-12 (124 itens, 6 categorias), materializada apenas em `MENU_DATA`. Não há planilha/PDF/sistema da casa no repositório. Quem atualiza é o desenvolvedor (Adriano), manualmente no HTML, a pedido do restaurante via WhatsApp, dentro do escopo de manutenção proposto (até 2 atualizações/mês). Preços ainda aguardam conferência item a item contra o cardápio físico (pendências conhecidas: variantes de pastéis). Se o restaurante passar a atualizar sozinho, será necessária uma fonte estruturada (planilha/CMS) — fora do escopo atual.

---

## Pergunta 3

**Contexto:** `empacotamento-publicacao` — `.github/workflows/extrair-pacotes.yml` só dispara em push de `pacotes/**`, mas `pacotes/` não existe no estado atual; a pasta foi usada na carga inicial (`6f88442`/`865a60e`).
**Spec afetada:** [`_reversa_sdd/empacotamento-publicacao/requirements.md`, `_reversa_sdd/empacotamento-publicacao/design.md`]
**Pergunta:** O fluxo de `pacotes/` continua ativo? Quem gera e envia os zips, com que frequência e o que deve entrar neles?
**Impacto:** Define se o workflow permanece como está, é removido ou vira processo documentado; também afeta a origem de `fonte/`, `assets/` e `fotos-originais/`.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** O fluxo de `pacotes/` foi usado uma única vez, na carga inicial das pastas do projeto (194 arquivos), gerado pelo ambiente externo de IA e enviado via navegador; os zips foram removidos após a extração. Não é um fluxo recorrente nem há frequência definida. Recomendação: manter o workflow documentado como mecanismo de carga em massa eventual, ou removê-lo se a reimplementação tiver acesso direto de escrita ao repositório. `fonte/`, `assets/` e `fotos-originais/` vieram dessa carga.

---

## Pergunta 4

**Contexto:** `empacotamento-publicacao` — `netlify.toml` usa `publish = "."`, portanto a raiz inteira do repositório é candidata a publicação, incluindo `fonte/`, `fotos-originais/`, `docs/` e `README.md`.
**Spec afetada:** [`_reversa_sdd/empacotamento-publicacao/requirements.md`, `_reversa_sdd/empacotamento-publicacao/design.md`]
**Pergunta:** Publicar também essas pastas de manutenção/pesquisa é intencional, ou apenas o cardápio deve ficar público?
**Impacto:** Define se o deploy precisa restringir diretórios/arquivos (o que muda a estratégia de publicação e a superfície pública).

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Não foi uma decisão de produto expor `fonte/`, `fotos-originais/` e `docs/`; é consequência de `publish = "."`. O repositório já é público no GitHub, então não há segredo nessas pastas, mas o ideal é publicar apenas o cardápio (raiz: `index.html`, `og-cover.jpg`, `favicon-logo.png`). Decisão (confirmada pelo Adriano em 2026-12-17): restringir o publish (pasta de saída só com o artefato) ou usar redirects/headers para bloquear as pastas de manutenção, mantendo o repositório como arquivo do projeto.

---

## Pergunta 5

**Contexto:** `sacolinha` — o carrinho existe apenas em memória; recarregar a página esvazia o pedido. Não há storage, cookies ou backend.
**Spec afetada:** [`_reversa_sdd/sacolinha/requirements.md`, `_reversa_sdd/sacolinha/tasks.md`]
**Pergunta:** Perder a sacolinha ao recarregar é aceitável? Deve haver persistência (local) e/ou reaproveitamento de um pedido anterior?
**Impacto:** Define campos, armazenamento e requisitos de sessão; se persistir, muda o modelo de dados e regras de limpeza/expiração.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Hoje perder a sacolinha ao recarregar é o comportamento aceito (pedido é montado e enviado numa sessão só, no local). Decisão (confirmada pelo Adriano em 2026-12-17): adotar persistência local (`localStorage`) com expiração curta (ex.: mesmo dia) e limpeza após enviar o pedido, sem backend. Reaproveitar pedido anterior ('pedir de novo') fica fora do escopo até haver demanda do restaurante.

---

## Pergunta 6

**Contexto:** `pedido-whatsapp` — a mensagem não inclui nome do cliente, mesa, endereço ou forma de pagamento; só há observação livre.
**Spec afetada:** [`_reversa_sdd/pedido-whatsapp/requirements.md`, `_reversa_sdd/pedido-whatsapp/contracts.md`]
**Pergunta:** O restaurante precisa de algum dado estruturado do cliente/pedido (ex.: nome, mesa, endereço)? Ou a observação livre basta?
**Impacto:** Adiciona campos, formatos e possivelmente telas; altera o contrato da mensagem e a privacidade/coleta de dados.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Por enquanto a observação livre basta: o atendimento é presencial/no local e o WhatsApp já identifica o cliente pelo número. Nome e mesa seriam úteis se o pedido passar a ser feito da mesa pelo QR code; endereço só se houver delivery. Decisão (confirmada pelo Adriano em 2026-12-17): manter apenas a observação livre por enquanto, sem campo de mesa; se o QR passar a ser usado por mesa, adicionar campo opcional 'mesa' na sacolinha, incluído na mensagem.

---

## Pergunta 7

**Contexto:** `pedido-whatsapp` / `domain` — o sistema não tem pagamento, entrega, status, estoque, disponibilidade por horário nem pedido mínimo; o pedido termina no WhatsApp.
**Spec afetada:** [`_reversa_sdd/pedido-whatsapp/requirements.md`, `_reversa_sdd/detalhe-item/requirements.md`]
**Pergunta:** O escopo deve permanecer apenas "consultar cardápio e enviar mensagem pelo WhatsApp", ou pagamento/entrega/status/disponibilidade devem entrar no sistema?
**Impacto:** Se expandir, muda a arquitetura (backend, banco, autenticação); se permanecer, isso deve constar como restrição explícita.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** O escopo permanece apenas 'consultar cardápio e enviar mensagem pelo WhatsApp', sem pagamento, entrega, status, estoque, disponibilidade por horário ou pedido mínimo. Isso é restrição explícita de arquitetura: sem backend, sem banco, sem autenticação, custo de operação zero e sem comissão. Expansões futuras exigiriam nova decisão de produto e arquitetura.

---

## Pergunta 8

**Contexto:** `detalhe-item` — para um item que tem variante com álcool (gin permitido) e variante sem álcool, o código mantém a linha de gin visível, mas desabilita o checkbox e mostra "Disponível na opção com álcool". O README diz que a opção de gin "some nos itens sem álcool".
**Spec afetada:** [`_reversa_sdd/detalhe-item/requirements.md`, `_reversa_sdd/detalhe-item/design.md`]
**Pergunta:** Qual comportamento é o desejado nessas variantes sem álcool: desabilitar e mostrar a dica (atual) ou ocultar a opção de gin?
**Impacto:** Define a UI e o texto do README/spec; pode afetar a expectativa do cliente.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Manter o comportamento atual do código: linha de gin visível, checkbox desabilitado e dica 'Disponível na opção com álcool'. Isso ensina o cliente que a opção existe e evita a impressão de que o item não tem versão com gin. Corrigir o README, que diz que a opção 'some'.

---

## Pergunta 9

**Contexto:** `identidade-contato` — o site exibe nome, orla/localização resumida, Instagram e WhatsApp, mas não exibe horário de funcionamento, telefone fixo, endereço completo nem avaliações. O `docs/informacoes-coletadas.md` tem dados de pesquisa (não validados) sobre endereço/telefone.
**Spec afetada:** [`_reversa_sdd/identidade-contato/requirements.md`, `_reversa_sdd/identidade-contato/tasks.md`]
**Pergunta:** Horário de funcionamento, telefone fixo e endereço completo devem aparecer no site? Se sim, quais são os dados oficiais?
**Impacto:** Altera o conteúdo do hero/rodapé, SEO e expectativa do cliente; os dados atuais do documento não são confirmados.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Não exibir por enquanto: horário, telefone fixo e endereço completo não estão confirmados (há dados divergentes de pesquisa em `docs/informacoes-coletadas.md` e no site antigo). O site exibe apenas nome, 'Orla da Aruana — Aracaju, Sergipe', Instagram @caribeachbar e WhatsApp de pedidos (79) 99849-7510, confirmados. Quando o restaurante confirmar endereço/horários oficiais, incluir no rodapé e nos metadados. Pendente apenas a confirmação do restaurante sobre endereço e horários oficiais.

---

## Pergunta 10

**Contexto:** `busca-filtros` — a busca indexa nome, descrição, grupo e título da categoria; não indexa labels de variante nem id. Buscar "jarra" não encontra os sucos.
**Spec afetada:** [`_reversa_sdd/busca-filtros/requirements.md`]
**Pergunta:** A busca deve passar a considerar labels de variante (ex.: "jarra", "com gin") e/ou id do item, ou permanece nos campos atuais?
**Impacto:** Muda o conjunto de resultados e a implementação de `matches`; pode introduzir resultados inesperados.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Sim, a busca deve considerar labels de variante (ex.: 'jarra', 'unidade', 'com queijo'), porque é como o cliente procura. Id do item não deve ser indexado (é interno). Implementar incluindo os labels de variante e de grupo no texto pesquisável de `matches`, mantendo nome/descrição/categoria.

---

## Pergunta 11

**Contexto:** `acessibilidade-navegacao` — há boas práticas no código (diálogos, foco, ARIA, reduced-motion), mas nenhuma auditoria WCAG/leitor de tela e nenhum requisito formal de navegadores (usa `inert`, CSS `:has`, `color-mix`, `svh`).
**Spec afetada:** [`_reversa_sdd/acessibilidade-navegacao/requirements.md`, `_reversa_sdd/acessibilidade-navegacao/tasks.md`]
**Pergunta:** Existe requisito formal de acessibilidade (ex.: WCAG 2.1 AA) e um suporte mínimo de navegadores? Devo incluir auditoria como tarefa obrigatória?
**Impacto:** Define critérios de aceitação, testes e fallbacks; pode afetar CSS e HTML.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Não há requisito formal WCAG contratado, mas as boas práticas atuais (diálogos, foco, ARIA, reduced-motion) devem ser mantidas como critério de aceitação. Decisão (confirmada pelo Adriano em 2026-12-17): adotar WCAG 2.1 AA como meta de qualidade (sem auditoria formal obrigatória nesta fase) e suporte a navegadores modernos dos últimos 2 anos (Chrome/Android e Safari/iOS recentes); recursos como `inert`, `:has`, `color-mix` e `svh` devem degradar sem quebrar o pedido.

---

## Pergunta 12

**Contexto:** `pedido-whatsapp/contracts.md` — o formato da mensagem (cabeçalho, linhas `Nx item (extras) — subtotal`, `Total`, `Obs:`) foi extraído do código; não há validação registrada do atendimento.
**Spec afetada:** [`_reversa_sdd/pedido-whatsapp/requirements.md`, `_reversa_sdd/pedido-whatsapp/contracts.md`]
**Pergunta:** O formato atual da mensagem está validado pelo atendimento do restaurante? Precisa de campos/ordenação/versão diferentes?
**Impacto:** O formato é o contrato com o atendimento; mudanças afetam `WhatsAppMessage` e possivelmente o treinamento da equipe.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** O formato atual não foi validado formalmente pelo atendimento; foi desenhado para leitura rápida no WhatsApp (cabeçalho, linhas `Nx item (extras) — subtotal`, total e observação) e testado pelo desenvolvedor. Deve ser validado com o restaurante na entrega; até lá, tratar o formato como contrato vigente e qualquer mudança como alteração versionada de `WhatsAppMessage`.

---

## Pergunta 13

**Contexto:** `catalogo` — não há validação em runtime de ids duplicados, preços ausentes/negativos ou variantes incompletas; grupos e variantes não têm id explícito (identidade posicional).
**Spec afetada:** [`_reversa_sdd/catalogo/requirements.md`, `_reversa_sdd/catalogo/design.md`, `_reversa_sdd/catalogo/tasks.md`]
**Pergunta:** Na reimplementação, deve haver validação de dados (schema/ids/preços) e ids explícitos para grupos/variantes, ou o comportamento legado deve ser mantido?
**Impacto:** Define requisitos de robustez e futura persistência; ids explícitos facilitam integração, mas alteram o modelo.

**Status:** ✅ Respondida em 2026-12-17

**Resposta:** Sim: na reimplementação deve haver validação de dados em tempo de build/teste (ids únicos, preço presente e não negativo, variantes completas, foto existente) e ids explícitos e estáveis para grupos e variantes, sem mudar o comportamento visível. Isso protege a manutenção manual atual e prepara persistência/integrações futuras.

---

## Resumo das perguntas

| # | Tema | Pergunta curta |
|---|---|---|
| 1 | Empacotamento | Como o `index.html` raiz é gerado? |
| 2 | Catálogo | Qual é a fonte autoritativa dos dados? |
| 3 | Pacotes | O fluxo `pacotes/` continua ativo e quem o alimenta? |
| 4 | Publicação | Expor `fonte/`, `fotos-originais/`, `docs/` é intencional? |
| 5 | Sacolinha | Persistir/reaproveitar o pedido? |
| 6 | Pedido | Precisa de nome/mesa/endereço estruturados? |
| 7 | Escopo | Pagamento/entrega/status/estoque entram no sistema? |
| 8 | Gin | Desabilitar ou ocultar a opção em variante sem álcool? |
| 9 | Contato | Exibir horário/telefone/endereço completo? |
| 10 | Busca | Indexar variantes/id? |
| 11 | Acessibilidade | Requisito WCAG e navegadores-alvo? |
| 12 | WhatsApp | O formato da mensagem está validado? |
| 13 | Catálogo | Validar dados/ids na reimplementação? |

> Todas as 13 perguntas foram respondidas; as decisões estão refletidas nas specs e no `confidence-report.md`.
