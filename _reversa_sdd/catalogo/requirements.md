# Catálogo

> Unit `catalogo` · Spec gerada pelo **Redator** (Reversa 1.3.7) em 2026-12-17
> Fontes: `index.html` (linhas indicadas; em `fonte/index.html`, subtraia 10), `README.md`, `data-dictionary.md`, `domain.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 O catálogo é a **fonte única dos dados do cardápio** do Caribe Beach Bar: 6 categorias, 13 grupos, 124 itens, 44 variantes e 124 fotos, vivendo no array literal `MENU_DATA`. Ele resolve a necessidade de exibir produtos com preços corretos, variantes e fotos sem banco de dados, servidor ou build, e é consumido pela busca, pelo detalhe do item, pela sacolinha e pela mensagem de WhatsApp.

## Responsabilidades

- 🟢 Modelar Categoria → Grupo → Item → Variante a partir de dados literais.
- 🟢 Representar preços em centavos e formatá-los para exibição em pt-BR.
- 🟢 Calcular o preço unitário do item (preço próprio ou da variante) com acréscimo de gin.
- 🟢 Expor o nome de pedido (`orderPrefix + name`) e o rótulo de metadados (`categoria` ou `categoria · grupo`).
- 🟢 Renderizar chips, preços, itens, grupos e seções de categoria em HTML escapado.

## Regras de Negócio

- 🟢 **BR-01:** O catálogo atual tem 6 categorias, 13 grupos, 124 itens, 44 variantes e 124 fotos.
- 🟢 **BR-02:** Preços são inteiros em centavos (`priceCents`); a formatação `R$ 1.234,56` ocorre só na exibição.
- 🟢 **BR-03:** Item com variantes tem `priceCents = null`; item sem variantes tem preço próprio.
- 🟢 **BR-04:** O nome de pedido é `orderPrefix + name`; o prefixo do item sobrescreve o do grupo (1 item: `"Pastel "`).
- 🟢 **BR-05:** Cada variante tem `label`, `priceCents` e `allowsGin` (default `false`).
- 🟢 **BR-06:** O rótulo do detalhe é `categoryTitle` ou `categoryTitle · groupName`.
- 🟢 **BR-07:** Descrição é opcional (vazia em 101 de 124 itens); foto é opcional no modelo (os 124 itens atuais têm foto).
- 🟢 **BR-08:** Notas de categoria/grupo são exibidas quando não vazias.
- 🟢 Os 124 ids de item são únicos; ids seguem `categoria-grupo-nome` (ex.: `sucos-sucos-de-polpa-acerola`).
- 🟢 Não há validação em runtime de campos, ids duplicados ou preços negativos.
- 🟢 **Q2:** a fonte autoritativa é a transcrição do cardápio físico (124 itens, 6 categorias) fornecida pelo proprietário/desenvolvedor em 2026-12-12, materializada em `MENU_DATA`; a atualização é manual pelo desenvolvedor (Adriano), a pedido do restaurante, até 2 atualizações/mês; preços ainda aguardam conferência item a item (variantes de pastéis).

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Construir o catálogo a partir de `MENU_DATA`, criando objetos de domínio para categorias, grupos, itens e variantes. | Must | 🟢 | Após a carga, `catalog.totalItems === 124` e há 6 categorias. |
| RF-02 | Permitir categoria com 0..N grupos e grupo com 0..N itens; grupos podem ter nome vazio. | Must | 🟢 | Almoço e Petiscos são grupos sem nome e continuam renderizando seus itens. |
| RF-03 | Formatar valores em centavos como moeda pt-BR (`R$ `, vírgula decimal, ponto de milhar). | Must | 🟢 | `Money.format(14000)` → `R$ 140,00`; `Money.format(123456)` → `R$ 1.234,56`. |
| RF-04 | Exibir o preço do item quando não há variantes. | Must | 🟢 | Moqueca de Peixe exibe `R$ 140,00`. |
| RF-05 | Exibir um preço por variante quando o item tem variantes. | Must | 🟢 | Acerola exibe `Copo R$ 7,00` e `Jarra R$ 15,00`. |
| RF-06 | Calcular o preço unitário somando o acréscimo de gin quando aplicável. | Must | 🟢 | Variante "Com álcool" de R$ 28,00 com gin → R$ 33,00. |
| RF-07 | Compor o nome de pedido com prefixo de grupo e permitir override por item. | Must | 🟢 | Acerola → `Suco de Acerola`; Misto → `Pastel Misto Presunto e Queijo`. |
| RF-08 | Expor o rótulo de metadados (`categoria` ou `categoria · grupo`). | Should | 🟢 | Moqueca de Peixe → `Almoço`; Caipirinha de Limão → `Coquetéis & Drinks · Drinks & caipirinhas`. |
| RF-09 | Renderizar descrição somente quando preenchida. | Should | 🟢 | Itens com descrição a exibem; os 101 sem descrição não exibem elemento de descrição. |
| RF-10 | Renderizar thumb (foto, alt e `object-position`) quando o item tem foto; omitir quando não tem. | Should | 🟢 | Itens atuais têm thumb; item sem foto renderiza sem `<img>`. |
| RF-11 | Renderizar categoria com imagem, tag, título, subtítulo e grupos; grupos com nome, banner e nota opcionais. | Must | 🟢 | As 6 seções aparecem na ordem do array, com seus grupos. |
| RF-12 | Exibir nota de categoria/grupo quando existir. | Should | 🟢 | Categoria Almoço exibe a nota "Os almoços servem de duas a três pessoas...". |
| RF-13 | Expor contagens: itens por categoria e total geral. | Should | 🟢 | Chips usam `itemCount`; "Tudo" usa `124`. |
| RF-14 | Permitir localizar um item pelo id (`findItem`). | Should | 🟢 | `findItem("almoco-moqueca-de-peixe")` retorna o item; id desconhecido retorna `null`. |

| RF-15 | Validar os dados do catálogo em tempo de build/teste (ids únicos, preço presente e não negativo, variantes completas, foto existente). | Must | 🟢 (Q13) | A validação falha com id duplicado/preço ausente/foto inexistente e passa nos dados atuais. |
| RF-16 | Ter ids explícitos e estáveis para grupos e variantes, sem alterar o comportamento visível. | Must | 🟢 (Q13) | Cada grupo e variante tem id estável; a UI continua exibindo os mesmos dados. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Portabilidade | O catálogo roda em HTML/CSS/JS estáticos, sem servidor, banco ou build. | `README.md`; `netlify.toml`; ausência de `package.json` | 🟢 |
| Desempenho | Imagens de lista/categoria/banner usam `loading="lazy"`. | `index.html` L2571, L2581, L2591 | 🟢 |
| Segurança | Nome, descrição, labels, alt e preços passam por escape HTML. | `escapeHtml` L2535–L2538; views L2560–L2594 | 🟢 |
| Acessibilidade | Fotos têm texto alternativo; ALT de categoria/grupo é exibido; itens são botões com `aria-label`. | L2566–L2576, L2589–L2594 | 🟢 |
| Compatibilidade | Conteúdo em pt-BR; fonte com fallback `system-ui, sans-serif`. | `lang="pt-BR"`; L23, L35 | 🟢 |

> Requisitos não funcionais inferidos do código; validar com o responsável de operação.

## Critérios de Aceitação

```gherkin
🟢 Cenário: carga do catálogo
Dado o array MENU_DATA com 6 categorias e 124 itens
Quando o catálogo é construído
Então existem 6 categorias, 13 grupos, 44 variantes e totalItems = 124

🟢 Cenário: preço de item com variantes
Dado o item "Acerola" com variantes Copo (700) e Jarra (1500)
Quando o preço é renderizado
Então são exibidos "Copo R$ 7,00" e "Jarra R$ 15,00"

🟢 Cenário: preço próprio sem variantes
Dado o item "Moqueca de Peixe" com priceCents = 14000
Quando o preço é renderizado
Então é exibido "R$ 140,00"

🟢 Cenário: acréscimo de gin
Dado o item "Coquetel de Morango" com variante "Com álcool" de 3000 e allowsGin = verdadeiro
Quando o preço unitário é calculado com gin
Então o resultado é 3500 centavos

🟢 Cenário: prefixo de pedido
Dado o item "Acerola" em um grupo com orderPrefix "Suco de "
Quando orderName é consultado
Então o nome é "Suco de Acerola"

🟢 Cenário: override de prefixo no item
Dado o item "Misto Presunto e Queijo" com orderPrefix "Pastel "
Quando orderName é consultado
Então o nome é "Pastel Misto Presunto e Queijo"

🟢 Cenário: item com id inexistente
Dado um id que não existe no catálogo
Quando findItem(id) é chamado
Então a função retorna nulo e nenhum item é aberto
🟢 Cenário: validação de dados em build/teste (Q13)
Dado MENU_DATA com um id duplicado ou preço ausente
Quando a validação de build/teste é executada
Então o build/teste falha com a descrição do problema

🟢 Cenário: ids explícitos e estáveis (Q13)
Dado os dados carregados
Quando grupos e variantes são consultados
Então cada um possui um id explícito e estável
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Modelagem Categoria/Grupo/Item/Variante | Must | Base de todas as telas e do pedido |
| Preços em centavos e formatação | Must | Caminho crítico do pedido |
| Preço por variante e acréscimo de gin | Must | Regra de negócio central |
| Nome de pedido com prefixo | Must | Usado na sacolinha e na mensagem |
| Renderização de lista/categoria | Must | Entrega visível do catálogo |
| Metadados, notas e contagens | Should | Importante, mas não impede pedido |
| Busca por id | Should | Apoia o detalhe |
| Fotos/descrições opcionais | Should | Fallbacks previstos no código |
| Validação de dados em build/teste (Q13) | Must | Requisito confirmado pelo usuário; protege a manutenção manual |
| Ids explícitos de grupos/variantes (Q13) | Must | Requisito confirmado; prepara persistência/integrações |

## Rastreabilidade de Código

| Arquivo | Função / Classe | Cobertura |
|---|---|---|
| `index.html` | `CONFIG`, `Money`, `Variant`, `MenuItem`, `MenuGroup`, `Category`, `MenuCatalog` (L406–L623) | 🟢 |
| `index.html` | `MENU_DATA` (L627–L2526) | 🟢 |
| `index.html` | `MenuView.chipsHtml/priceHtml/itemHtml/groupHtml/categoryHtml/menuHtml` (L2549–L2606) | 🟢 |
| `fonte/index.html` | cópia com imagens em `assets/` (linhas = raiz − 10) | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q2/Q13:** fonte autoritativa (transcrição do cardápio físico, 2026-12-12) e validação/ids definidos; preços ainda aguardam conferência item a item.
- 🟢 **Q1:** geração do artefato revisada — processo atual externo (IA/Muse) + upload via navegador; reimplementação deve ter script reproduzível.
- 🟢 **Q13:** validação em build/teste e ids explícitos de grupos/variantes serão implementados na reimplementação.
- 🟢 **BR-44:** o README fala em imagens em `assets/`, mas o artefato publicado usa base64 (índice × fonte).
