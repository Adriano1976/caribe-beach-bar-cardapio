# Detalhe do Item, Tarefas de Implementação

> Unit `detalhe-item` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 Units `catalogo` e `sacolinha` implementadas (`MenuItem`, `Variant`, `Catalog.findItem`, `Cart.add`, `refreshCartFab`).
- [ ] 🟢 `acessibilidade-navegacao` disponível (`openOverlay`, `closeOverlay`, `showToast`, teclado) ou implementação equivalente no controller.
- [ ] 🟢 HTML do diálogo `#detail` e seus campos (L309–L359).
- [ ] 🟢 `CONFIG.maxQuantity`/`ginExtraCents` definidos.
- [ ] 🟢 Nenhum banco/schema; nenhuma variável de ambiente.

## Tarefas

- [ ] **T-01**, Implementar `OrderSelection` com estado inicial (variante 0, qty 1, gin falso), getters (`variant`, `ginAllowed`, `unitCents`, `totalCents`) e métodos (`selectVariant`, `setGin`, `changeQuantity`).
  - Origem no legado: `index.html:597-616`
  - Critério de pronto: gin desligado ao trocar para variante sem `allowsGin`; `setGin(true)` bloqueado se não permitido; quantidade clamp 1..99; preço/total corretos.
  - Confiança: 🟢

- [ ] **T-02**, Implementar `DetailView.variantsHtml(item)` com radios rotulados e primeira opção marcada.
  - Origem no legado: `index.html:2608-2617`
  - Critério de pronto: uma opção por variante; valor = índice; label/preço escapados; `checked` na primeira.
  - Confiança: 🟢

- [ ] **T-03**, Implementar `fillDetail(item)` (foto/fallback, `metaLabel`, nome, descrição condicional, variantes condicionais, linha de gin condicional).
  - Origem no legado: `index.html:2744-2765`
  - Critério de pronto: item sem foto/descrição/variantes oculta os respectivos blocos; ginRow visível só se `offersGin`.
  - Confiança: 🟢

- [ ] **T-04**, Implementar `refreshSelection()` (bloqueio de gin, preço unitário, quantidade, total, botões limites).
  - Origem no legado: `index.html:2766-2779`
  - Critério de pronto: checkbox desabilitado + dica quando `ginBlocked`; "−"/"+" desabilitados em 1/99; preço/total atualizados.
  - Confiança: 🟢

- [ ] **T-05**, Implementar `openDetail`/`closeDetail` integrados aos overlays e ao foco (devolver foco ao trigger).
  - Origem no legado: `index.html:2780-2796,2728-2741`
  - Critério de pronto: id inexistente não abre; seleção criada; foco inicial no Voltar; foco retorna ao item; `selection` anulada no fechamento.
  - Confiança: 🟢

- [ ] **T-06**, Implementar os listeners de variante, gin, quantidade, adicionar, voltar e Esc.
  - Origem no legado: `index.html:2885-2903,2920-2927`
  - Critério de pronto: cada alteração chama `refreshSelection`; Esc fecha o detalhe se aberto.
  - Confiança: 🟢

- [ ] **T-07**, Implementar `addSelectionToCart`: limpar observação, adicionar à sacolinha, fechar detalhe, atualizar FAB e exibir toast.
  - Origem no legado: `index.html:2841-2855,2829-2840`
  - Critério de pronto: linha criada/mesclada com variante, gin, obs e qty; toast "Adicionado ao pedido · Nx <orderName>"; FAB atualizado.
  - Confiança: 🟢

- [ ] **T-08**, Implementar o texto/rotulagem ARIA do diálogo e dos controles (dialog modal, rótulo do diálogo, aria-label de gin/quantidade, `aria-live` do total/quantidade).
  - Origem no legado: `index.html:309-359,2766-2779`
  - Critério de pronto: diálogo com `role="dialog"`, `aria-modal`, `aria-labelledby="detailName"`; controles rotulados.
  - Confiança: 🟢

- [ ] **T-09**, Manter o comportamento de gin em variante sem álcool (checkbox desabilitado + dica) e corrigir a documentação/README que diz que a opção "some" (Q8).
  - Origem no legado: `index.html:2764,2768-2772,329-336`
  - Critério de pronto: a UI mantém o comportamento; o README é corrigido quando permitido (fora do Reversa: `allowLegacyEdits=false`).
  - Confiança: 🟢

## Tarefas de Teste

- [ ] **TT-01**, Teste de abertura do detalhe para item com/sem variantes e id inexistente.
- [ ] **TT-02**, Teste de troca de variante e recálculo de preço.
- [ ] **TT-03**, Teste de gin: habilitado na variante com álcool; bloqueado com dica na sem álcool; oculto em item sem opção de gin.
- [ ] **TT-04**, Teste de limites de quantidade (1 e 99) e do total.
- [ ] **TT-05**, Teste de observação (trim/colapso de espaços) e limite de 200 caracteres.
- [ ] **TT-06**, Teste de "Adicionar": linha, FAB, toast, fechamento e foco.
- [ ] **TT-07**, Teste de fechamento por Voltar e Esc com restauração de foco.
- [ ] **TT-08**, Teste de acessibilidade básica: rótulos, live region, teclado.

## Tarefas de Migração de Dados

- 🟢 Não aplicável: sem banco/migração.

## Ordem Sugerida

1. T-01 e T-02 (modelo/view de seleção) — base dos cálculos.
2. T-03, T-04 e T-05 (preenchimento/atualização/abertura).
3. T-06 e T-07 (eventos e adição).
4. T-08 e T-09 (acessibilidade e decisão de gin).

## Lacunas Pendentes (🔴)

- 🟢 **Q8:** comportamento de gin validado; a divergência é apenas documental (corrigir README).
- 🟡 A seleção do detalhe não persiste; a sacolinha terá persistência local por Q5.
- 🟡 Sem testes automatizados; sem auditoria de acessibilidade.
- 🟡 Dependência de ids fixos do DOM; ausência de um elemento quebra o fluxo.
