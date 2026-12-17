# Busca e Filtros

> Unit `busca-filtros` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `domain.md`, `busca-filtros.md`, `code-analysis.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 Permite ao cliente encontrar itens no cardápio por texto livre (sem diferenciar caixa/acentos) e filtrar por categoria, mostrando contagem de resultados, destaque do termo e um estado vazio com ação para voltar ao cardápio completo. A busca e o filtro atuam sobre o catálogo em memória, sem servidor.

## Responsabilidades

- 🟢 Normalizar consulta e texto (minúsculas, sem acentos).
- 🟢 Filtrar itens por categoria e por substring de texto.
- 🟢 Renderizar chips de categoria com contagem e estado de seleção (`aria-pressed`).
- 🟢 Mostrar contagem de resultados, destacar a primeira ocorrência e exibir o estado vazio.
- 🟢 Controlar o botão de limpar busca, o botão de reset e a rolagem para a categoria selecionada.

## Regras de Negócio

- 🟢 **BR-09 (legado):** a busca é substring, sem diferenciar caixa/acento, sobre nome + descrição + nome do grupo + título da categoria; não inclui labels de variante nem id. 🟢 **Q10 (2026-12-17):** na reimplementação, incluir também os labels de variante (e os labels de grupo) no texto pesquisável; o id do item continua não indexado.
- 🟢 **BR-10:** o filtro de categoria aceita `"todos"` ou o id exato; categoria e busca são cumulativas.
- 🟢 **BR-11:** categorias e grupos sem itens visíveis são omitidos da renderização.
- 🟢 **BR-12:** os chips exibem a contagem total de cada categoria (`itemCount`), independentemente da busca.
- 🟢 **BR-13:** com termo, exibe "N item(ns) encontrado(s) para “termo”" (singular/plural); com zero resultados, exibe o estado vazio e o botão "Ver cardápio completo".
- 🟢 **BR-14:** o destaque (`<mark>`) marca a primeira ocorrência do termo normalizado em nome e descrição.
- 🟢 A categoria inicial é `"todos"`; `resetMenu` limpa busca e volta para `"todos"`.
- 🟢 Query só com espaços: o filtro usa string vazia (não filtra) e não exibe contagem, mas o botão de limpar aparece porque `uiState.query` é truthy.
- 🟢 A busca não tem debounce: executa a cada evento `input`.
- 🟢 Selecionar uma categoria (≠ "todos") rola a página até a seção `#sec-<id>`.
- 🟡 O índice de destaque é calculado sobre a string normalizada; casos com caracteres combinantes de comprimento divergente podem desalinhar o recorte (não observado nos dados atuais).

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Buscar itens por substring digitada, ignorando caixa e acentos. | Must | 🟢 | "CAMARAO", "camarão" e "camarao" produzem o mesmo conjunto. |
| RF-02 | Indexar o texto da busca sobre nome, descrição, nome do grupo, título da categoria e labels de variante/grupo (Q10). | Must | 🟢 | "pastel" encontra itens da categoria `caldinho`; "jarra" encontra os sucos com variante Jarra. |
| RF-03 | Indexar também labels de variante e de grupo; não indexar o id interno do item. | Must | 🟢 (Q10) | Buscar "jarra"/"com queijo" encontra itens com essas variantes; buscar um id interno não tem efeito. |
| RF-04 | Filtrar por categoria via chip; `"todos"` exibe todas. | Must | 🟢 | Clicar em "Bebidas" mostra somente 48 itens. |
| RF-05 | Aplicar categoria e busca de forma cumulativa. | Must | 🟢 | Categoria "Sucos" + busca "morango" mostra apenas os sucos que casam. |
| RF-06 | Renderizar chips "Tudo" + cada categoria, com `data-cat`, contagem e `aria-pressed`. | Must | 🟢 | "Tudo" tem contagem 124; o chip ativo tem `aria-pressed="true"`. |
| RF-07 | Manter a contagem dos chips igual ao total da categoria, mesmo com busca ativa. | Should | 🟢 | Buscar "camarao" não altera o número do chip "Bebidas". |
| RF-08 | Omitir categorias/grupos sem itens visíveis. | Must | 🟢 | Busca sem correspondência não renderiza seções. |
| RF-09 | Exibir contagem de resultados com plural/singular e texto original (trim) entre aspas curvas. | Should | 🟢 | 1 resultado → "1 item encontrado"; 2 → "2 itens encontrados". |
| RF-10 | Destacar com `<mark>` a primeira ocorrência do termo em nome e descrição. | Should | 🟢 | Buscar "acerola" marca "Acerola" no nome. |
| RF-11 | Exibir estado vazio quando não houver itens; botão "Ver cardápio completo" limpa busca e categoria. | Must | 🟢 | Busca "zzzz" mostra "Nada por aqui…"; clicar no botão mostra os 124 itens. |
| RF-12 | Exibir botão de limpar busca quando houver query; clicar limpa, re-renderiza e foca o campo. | Should | 🟢 | Após limpar, `#q` volta a "" e o foco está no campo. |
| RF-13 | Selecionar categoria rola até a seção correspondente (exceto "todos"). | Should | 🟢 | Clicar "Petiscos" rola até `#sec-petiscos`. |
| RF-14 | `resetMenu` restaura busca vazia, categoria "todos" e re-renderiza. | Should | 🟢 | Após reset, todos os chips mostram estado inicial e o menu exibe tudo. |
| RF-15 | Exibir contagem apenas quando a query normalizada não for vazia. | Should | 🟢 | Query só com espaços não exibe contagem; botão de limpar aparece. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Acessibilidade | Chips usam `aria-pressed`; contagem usa `role="status"`; busca tem `aria-label`. | `index.html` L279, L2871–L2874, L2550–L2558 | 🟢 |
| Desempenho | A busca re-renderiza o HTML completo do menu a cada tecla (`innerHTML`), sem debounce. | L2692–L2695, L2879 | 🟢 |
| Portabilidade | Toda a filtragem ocorre no navegador, sem chamadas de rede. | L457–L518, L2692–L2721; ausência de `fetch` | 🟢 |
| Compatibilidade | Normalização usa `String.prototype.normalize("NFD")`. | L619–L621 | 🟢 |
| Segurança | Nome, descrição e contagem são escapados antes de entrar no HTML; o termo destacado passa por `escapeHtml`. | L2535–L2547, L2572–L2573 | 🟢 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: busca sem acento e sem caixa
Dado o catálogo carregado
Quando o cliente digita "CAMARAO"
Então são exibidos os itens que contêm "camarão" em nome, descrição, grupo ou categoria

🟢 Cenário: filtro por categoria
Dado o catálogo carregado
Quando o cliente clica no chip "Bebidas"
Então somente itens da categoria "bebidas" são exibidos e o chip fica com aria-pressed="true"

🟢 Cenário: categoria + busca cumulativas
Dado o chip "Sucos" selecionado
Quando o cliente digita "morango"
Então só aparecem itens de Sucos que casam com "morango"

🟢 Cenário: busca sem resultados
Dado o catálogo carregado
Quando o cliente digita "zzzz"
Então o estado vazio fica visível e o botão "Ver cardápio completo" é exibido

🟢 Cenário: limpar busca
Dado que existe uma busca ativa
Quando o cliente clica no botão de limpar
Então o campo fica vazio, o menu é re-renderizado e o foco volta ao campo

🟢 Cenário: contagem e chips
Dado o chip "Tudo" e 124 itens
Quando uma busca com resultados parciais é feita
Então a contagem de resultados reflete o total visível e os chips continuam com as contagens totais

🟢 Cenário: destaque do termo
Dado o item "Acerola"
Quando o cliente busca "acer"
Então "Acer" é envolvido em <mark> no nome do item

🟢 Cenário: consulta só com espaços
Dado o campo de busca
Quando o cliente digita apenas espaços
Então nenhum filtro é aplicado, não há contagem e o botão de limpar é exibido

🟢 Cenário: termo com variante (Q10)
Dado o item "Acerola" com variante "Jarra"
Quando o cliente busca "jarra"
Então o item Acerola é encontrado
E buscar "com queijo" encontra itens com a variante "Com queijo"
E o id interno do item não é usado como termo de busca
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Busca textual normalizada | Must | Descoberta de itens no celular |
| Filtro por categoria | Must | Navegação principal do cardápio |
| Chips com estado e contagem | Must | Controle de filtro |
| Ocultar categorias/grupos vazios | Must | Evita resultados sem sentido |
| Contagem de resultados | Should | Feedback de busca |
| Destaque do termo | Should | Auxílio visual, não bloqueia pedido |
| Estado vazio + reset | Must | Recuperação do fluxo |
| Botão de limpar | Should | Conveniência |
| Rolagem para categoria | Should | Navegação |
| Busca em labels de variante/grupo (Q10) | Must | Requisito confirmado pelo usuário; o id não é indexado |

## Rastreabilidade de Código

| Arquivo | Função / Classe | Cobertura |
|---|---|---|
| `index.html` | `Text.normalize`, `MenuItem.matches`, `MenuCatalog.filter` (L457–L518, L618–L623) | 🟢 |
| `index.html` | `escapeHtml`, `highlightHtml`, `MenuView.chipsHtml/menuHtml` (L2535–L2606) | 🟢 |
| `index.html` | `uiState`, `renderChips`, `markActiveChip`, `renderMenu`, `selectCategory`, `resetMenu` (L2668–L2721) | 🟢 |
| `index.html` | listeners de chips, busca, limpar e reset (L2871–L2883) | 🟢 |
| `fonte/index.html` | cópia equivalente (linhas = raiz − 10) | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q10:** variantes/grupo passam a ser indexados; id não.
- 🟡 Destaque pode desalinhar em caracteres combinantes fora da faixa removida (não observado).
- 🟢 **Q13:** validação em build/teste será adicionada na reimplementação (ver `catalogo`).
- 🟢 Divergência de artefatos: alterações na busca precisam ser replicadas em raiz e fonte (DT-01/DT-02).
