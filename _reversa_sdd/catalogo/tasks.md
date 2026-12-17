# Catálogo, Tarefas de Implementação

> Unit `catalogo` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 Dados do cardápio (`MENU_DATA`) disponíveis com 6 categorias, 13 grupos, 124 itens e 44 variantes (ou fonte autoritativa equivalente).
- [ ] 🟢 Constantes de negócio (`CONFIG`) definidas conforme unit `identidade-contato`/`pedido-whatsapp`.
- [x] 🟢 Decisão Q1: fonte é origem; raiz é artefato gerado fora do repositório por processo assistido por IA (Muse); a reimplementação deve ter script reproduzível.
- [ ] 🟢 Nenhum schema/migration de banco é necessário (não há banco).
- [ ] 🟢 Nenhuma variável de ambiente é usada pelo sistema.

## Tarefas

- [ ] **T-01**, Importar `MENU_DATA` com a estrutura Categoria → Grupo → Item → Variante (incluindo fotos, notas, prefixos e `allowsGin`).
  - Origem no legado: `index.html:627-2526`
  - Critério de pronto: 6 categorias, 13 grupos, 124 itens, 44 variantes e 124 fotos; ids únicos; preços em centavos.
  - Confiança: 🟢

- [ ] **T-02**, Implementar `Money.format(cents)` com moeda pt-BR.
  - Origem no legado: `index.html:413-419`
  - Critério de pronto: `14000` → `R$ 140,00`; `123456` → `R$ 1.234,56`.
  - Confiança: 🟢

- [ ] **T-03**, Implementar `Variant` e `MenuItem` (campos, defaults, getters `hasVariants`, `offersGin`, `orderName`, `metaLabel`, `unitPriceCents`).
  - Origem no legado: `index.html:423-463`
  - Critério de pronto: variante default `allowsGin = false`; `priceCents` aceita `null`; preço unitário soma `ginExtraCents` quando `withGin`; `orderName` aplica prefixo.
  - Confiança: 🟢

- [ ] **T-04**, Implementar `MenuGroup` e `Category` com propagação de contexto (`categoryTitle`, `groupName`, `orderPrefix`) e `itemCount`.
  - Origem no legado: `index.html:465-489`
  - Critério de pronto: `Category.itemCount` soma itens dos grupos; item sem `orderPrefix` herda o do grupo; override do item funciona.
  - Confiança: 🟢

- [ ] **T-05**, Implementar `MenuCatalog` com `itemsById` (Map), `totalItems`, `findItem` e `filter` (este último em coordenação com `busca-filtros`).
  - Origem no legado: `index.html:492-518`
  - Critério de pronto: `findItem` retorna item ou `null`; `totalItems = 124`; `filter` mantém a semântica da unit de busca.
  - Confiança: 🟢

- [ ] **T-06**, Implementar `MenuView.chipsHtml/priceHtml/itemHtml/groupHtml/categoryHtml/menuHtml` com escape de texto.
  - Origem no legado: `index.html:2535-2606`
  - Critério de pronto: preço único vs. blocos por variante; thumb só com foto; descrição só quando não vazia; nome de grupo/banner/nota opcionais; HTML escapado.
  - Confiança: 🟢

- [ ] **T-07**, Implementar a formatação de preço de item com variantes (um preço por variante) na lista.
  - Origem no legado: `index.html:2560-2565`
  - Critério de pronto: Acerola mostra Copo R$ 7,00 e Jarra R$ 15,00.
  - Confiança: 🟢

- [ ] **T-08**, Implementar o cabeçalho de categoria (imagem, tag, título, subtítulo) e a nota opcional.
  - Origem no legado: `index.html:2589-2600`
  - Critério de pronto: 6 seções na ordem dos dados; nota de Almoço e Drinks visível; imagem/alt da categoria.
  - Confiança: 🟢

- [ ] **T-09**, Inicializar o catálogo no bootstrap e disparar a renderização de chips e menu.
  - Origem no legado: `index.html:2528-2529,2940-2943`
  - Critério de pronto: ao abrir a página, chips e 6 categorias são exibidos; "Tudo" mostra 124.
  - Confiança: 🟢

- [ ] **T-10**, Implementar validação de dados em tempo de build/teste (ids únicos, preço presente e não negativo, variantes completas, foto existente).
  - Origem no legado: não existe — `index.html:433-444` (requisito confirmado em Q13)
  - Critério de pronto: build/teste falha para dados inválidos e passa para os 124 itens atuais.
  - Confiança: 🟢

- [ ] **T-11**, Atribuir ids explícitos e estáveis a grupos e variantes, sem alterar o comportamento visível.
  - Origem no legado: grupos/variantes usam posição no array (Q13)
  - Critério de pronto: ids estáveis presentes; a UI não muda.
  - Confiança: 🟢

- [ ] **T-12**, Conferir preços item a item contra o cardápio físico (pendência Q2; variantes de pastéis).
  - Origem no legado: `MENU_DATA`; dados fornecidos em 2026-12-12
  - Critério de pronto: divergências resolvidas com o proprietário/desenvolvedor.
  - Confiança: 🔴

## Tarefas de Teste

- [ ] **TT-01**, Testar a carga do catálogo (contagens e ids únicos) — ver `requirements.md`.
- [ ] **TT-02**, Testar `Money.format` com valores sem milhar, com milhar e centavos.
- [ ] **TT-03**, Testar item com variantes (preço por variante) e item sem variantes (preço próprio).
- [ ] **TT-04**, Testar o laço do gin: variante com `allowsGin` soma 500 centavos; variante sem `allowsGin` não deve ser aceita pela seleção.
- [ ] **TT-05**, Testar `orderName` com prefixo de grupo e com override de item.
- [ ] **TT-06**, Testar `findItem` com id válido e id inexistente (`null`).
- [ ] **TT-07**, Testar renderização condicional: item sem foto, item sem descrição, grupo sem nome, grupo com banner, categoria com e sem nota.
- [ ] **TT-08**, Testar escape de HTML em nome/descrição/labels (dados maliciosos) na view.

- [ ] **TT-09**, Testar validação de dados (id duplicado, preço inválido, variante incompleta, foto ausente) — Q13.
- [ ] **TT-10**, Verificar ids explícitos/estáveis de grupos e variantes — Q13.

## Tarefas de Migração de Dados

- 🟢 Não aplicável: não há banco de dados; os dados são literais no HTML. A "migração" é a importação de `MENU_DATA` (T-01).

## Ordem Sugerida

1. T-01 e T-02 (dados e formatação) — base de todo o restante.
2. T-03, T-04 e T-05 (modelo) — dependem dos dados/constantes.
3. T-06, T-07 e T-08 (views) — dependem do modelo.
4. T-09 (bootstrap) — depende das views.
5. T-10 e TT-01..TT-08 — validação/decisão e testes.

## Lacunas Pendentes (🔴)

- 🟢 **Q1:** processo atual confirmado (externo, IA/Muse + upload); reimplementação requer script reproduzível.
- 🟢 **Q2:** fonte = transcrição do cardápio físico (2026-12-12); atualização manual pelo desenvolvedor.
- 🟢 **Q13:** validação em build/teste e ids explícitos serão implementados; resta conferir preços item a item (pendência Q2).
- 🟢 README × artefato base64 inconsistentes (BR-44): corrigir guia de atualização.
