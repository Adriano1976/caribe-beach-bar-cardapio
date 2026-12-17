# Detalhe do Item

> Unit `detalhe-item` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `domain.md`, `detalhe-item.md`, `permissions.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 Apresenta o detalhe de um item do cardápio e permite ao cliente escolher variante, adicionar gin (quando permitido), definir quantidade e observação, ver o total do item e adicioná-lo à sacolinha. O item é escolhido por id; o estado da escolha é transitório e vive em memória.

## Responsabilidades

- 🟢 Abrir/fechar o diálogo de detalhe de um item e preencher seus dados.
- 🟢 Gerenciar a seleção (variante, gin, quantidade) e recalcular preço unitário/total.
- 🟢 Aplicar as regras de gin e de limite de quantidade.
- 🟢 Limpar/validar a observação e adicionar o item à sacolinha com feedback.
- 🟢 Gerenciar foco/teclado/ARIA do diálogo (em conjunto com `acessibilidade-navegacao`).

## Regras de Negócio

- 🟢 **BR-15:** a seleção inicia na primeira variante (`variantIndex = 0`), quantidade 1 e gin desligado.
- 🟢 **BR-16:** gin só é permitido quando a variante selecionada tem `allowsGin`; o acréscimo é `CONFIG.ginExtraCents` (500 centavos); trocar para variante sem gin desliga a marcação.
- 🟢 **BR-17:** se o item tem alguma variante com gin, a linha de gin aparece; em variante sem álcool o checkbox fica desabilitado com dica "Disponível na opção com álcool". Itens sem nenhuma variante de gin não exibem a linha.
- 🟢 **BR-18:** quantidade entre 1 e 99 (`CONFIG.maxQuantity`), com botões desabilitados nos limites.
- 🟢 **BR-19:** preço unitário = preço da variante (ou do item) + gin; total do botão = preço unitário × quantidade.
- 🟢 **BR-20:** a observação do item é limpa (trim + espaços colapsados) ao adicionar; o campo HTML limita 200 caracteres.
- 🟢 **BR-21:** 9 itens oferecem gin, todos da categoria Coquetéis & Drinks.
- 🟢 O nome do item no detalhe é `item.name`; o nome adicionado à sacolinha é `item.orderName`.
- 🟢 Itens sem foto usam fallback textual; itens sem descrição escondem o parágrafo; itens sem variantes escondem o grupo de variantes.
- 🟢 Após adicionar, o detalhe fecha, o FAB é atualizado e um toast informa "Adicionado ao pedido · Nx Nome".
- 🟢 Fechar devolve o foco ao botão que abriu o detalhe.
- 🟢 **Q8 (2026-12-17):** manter o comportamento atual — linha de gin visível, checkbox desabilitado e dica "Disponível na opção com álcool" em variante sem álcool de item com gin; o README deve ser corrigido (fora do escopo de edição do Reversa: `allowLegacyEdits=false`).

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Abrir o detalhe a partir do clique em um item (por id), ignorando ids inexistentes. | Must | 🟢 | Clique abre o diálogo; id desconhecido não altera a tela. |
| RF-02 | Exibir foto do item com alt/posição ou fallback textual com o nome. | Should | 🟢 | Item com foto mostra imagem; item sem foto mostra nome no fallback. |
| RF-03 | Exibir metadados (categoria ou categoria · grupo), nome, preço, descrição (se houver) e variantes (se houver). | Must | 🟢 | Moqueca de Peixe exibe "Almoço", nome, R$ 140,00 e descrição; Acerola exibe opções Copo/Jarra. |
| RF-04 | Renderizar variantes como opções mutuamente exclusivas, com a primeira marcada por padrão. | Must | 🟢 | Ao abrir, apenas a primeira variante está selecionada. |
| RF-05 | Mostrar/comportar a opção de gin conforme regras: linha visível se o item oferece gin; habilitada só na variante com `allowsGin`. | Must | 🟢 | Caipirinha (Vodka+gin) habilita; em "Sem álcool" o checkbox fica desabilitado com dica; Sucos não exibem a linha. |
| RF-06 | Atualizar preço unitário e total ao trocar variante, alternar gin ou alterar quantidade. | Must | 🟢 | "Com álcool" 3000 + gin → preço 3500; qtd 2 → total 7000. |
| RF-07 | Permitir quantidade de 1 a 99, desabilitando os controles nos limites. | Must | 🟢 | Em 1, "−" fica desabilitado; em 99, "+" fica desabilitado; digitação/valor não sai da faixa. |
| RF-08 | Permitir observação opcional de até 200 caracteres e limpá-la (trim/espaços) ao adicionar. | Should | 🟢 | "  sem   cebola  " é armazenada como "sem cebola". |
| RF-09 | Adicionar a seleção à sacolinha com item, variante, gin, observação e quantidade; fechar o detalhe; atualizar o FAB e exibir toast. | Must | 🟢 | Após adicionar, o FAB mostra contagem/total e o toast informa a quantidade e o nome de pedido. |
| RF-10 | Fechar o detalhe por Voltar ou Esc, devolvendo o foco ao item de origem. | Must | 🟢 | Foco retorna ao botão `.item` que abriu o diálogo. |
| RF-11 | Isolar o fundo (`inert`) e prender o foco no diálogo (em conjunto com a unit de acessibilidade). | Should | 🟢 | Tab circula apenas no detalhe; fundo não recebe foco. |
| RF-12 | Exibir totais/quantidades com `aria-live` e rótulos ARIA nos controles. | Should | 🟢 | Quantidade é `<output aria-live="polite">`; botões têm `aria-label`. |
| RF-13 | Não adicionar quando não houver seleção ativa. | Should | 🟢 | Chamada a `addSelectionToCart` sem seleção retorna sem efeito. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Acessibilidade | Diálogo modal com `role="dialog"`, `aria-modal`, `aria-labelledby`, foco inicial no Voltar, armadilha de foco e Esc. | `index.html` L309, L2728–L2741, L2780–L2796, L2920–L2937 | 🟢 |
| Desempenho | Re-renderização local (variantes/atributos) sem chamadas de rede. | L2762–L2779; ausência de `fetch` | 🟢 |
| Segurança | Nomes/labels/descrições escapados ao montar HTML; dados vêm do catálogo estático. | L2535–L2538, L2609–L2616 | 🟢 |
| Compatibilidade | Uso de `inert` apenas quando suportado; CSS `:has` para estados selecionados. | L2726; CSS L162–L189 | 🟢 |
| Portabilidade | Não depende de app do WhatsApp para selecionar/adicionar; só o pedido final usa deep link. | L2744–L2855 | 🟢 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: abrir detalhe de item sem variantes
Dado o cardápio carregado
Quando o cliente clica em "Moqueca de Peixe"
Então o diálogo exibe nome, R$ 140,00, descrição e observação, sem grupo de variantes

🟢 Cenário: troca de variante
Dado o item "Acerola" com variantes Copo (700) e Jarra (1500)
Quando o cliente seleciona "Jarra"
Então o preço unitário passa a R$ 15,00 e o total acompanha a quantidade

🟢 Cenário: gin habilitado
Dado o item "Caipirinha de Limão" com variante "Vodka" e allowsGin
Quando o cliente marca "Com gin"
Então o preço unitário aumenta em R$ 5,00 e o total é recalculado

🟢 Cenário: gin bloqueado em variante sem álcool
Dado o item "Coquetel de Morango" com variante "Sem álcool"
Quando o cliente seleciona "Sem álcool"
Então o checkbox de gin fica desabilitado e a dica "Disponível na opção com álcool." aparece

🟢 Cenário: limites de quantidade
Dado o detalhe aberto com quantidade 1
Quando o cliente clica em "−"
Então a quantidade permanece 1 e o botão "−" fica desabilitado
E ao chegar a 99, o botão "+" fica desabilitado

🟢 Cenário: adicionar à sacolinha
Dado o item "Moqueca de Peixe" com quantidade 2 e observação "sem cebola"
Quando o cliente clica em "Adicionar ao pedido"
Então o detalhe fecha, o FAB mostra 2 itens e R$ 280,00, e o toast informa "Adicionado ao pedido · 2x Moqueca de Peixe"

🟢 Cenário: observação limpa
Dado o campo de observação com "  sem   cebola  "
Quando o cliente adiciona o item
Então a observação armazenada é "sem cebola"

🟢 Cenário: item com id inexistente
Dado um id que não existe no catálogo
Quando openDetail é chamado
Então nada é aberto e nenhum erro visível ocorre

🟡 Cenário: acessibilidade do diálogo
Dado o detalhe aberto
Quando o cliente pressiona Esc
Então o detalhe fecha e o foco volta ao item que o abriu
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Abrir detalhe e exibir dados/variações | Must | Caminho crítico do pedido |
| Seleção de variante + preço/total | Must | Define o que será pedido |
| Gin permitido/bloqueado + acréscimo | Must | Regra de negócio central |
| Quantidade 1..99 | Must | Regra de negócio central |
| Adicionar à sacolinha + feedback | Must | Entrega do fluxo |
| Observação (200) e limpeza | Should | Importante para personalização |
| Fechar e devolver foco | Should | Acessibilidade/uso |
| ARIA/live/toque/teclado | Should | Acessibilidade |
| Guarda de seleção nula | Could | Robustez de borda |

## Rastreabilidade de Código

| Arquivo | Função / Classe | Cobertura |
|---|---|---|
| `index.html` | `OrderSelection` (L597–L616), `DetailView.variantsHtml` (L2608–L2617) | 🟢 |
| `index.html` | `openDetail`, `fillDetail`, `refreshSelection`, `closeDetail`, `addSelectionToCart` (L2744–L2855) | 🟢 |
| `index.html` | Listeners de variantes/gin/quantidade/Adicionar/Voltar (L2885–L2903) | 🟢 |
| `index.html` | Diálogo `#detail` e seus campos (L309–L359) | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q8:** comportamento de gin validado — desabilitar e mostrar a dica; corrigir o README.
- 🟡 A seleção do detalhe não é persistida (estado em memória); Q5 trata da sacolinha, não da seleção em andamento.
- 🟡 Sem teste automatizado nem auditoria de acessibilidade do diálogo.
- 🟢 Não há validação de dados do catálogo na abertura (mesma DT-05).
