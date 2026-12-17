# Sacolinha, Tarefas de Implementação

> Unit `sacolinha` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 Units `catalogo` e `detalhe-item` implementadas (`MenuItem`, `OrderSelection`, `addSelectionToCart`).
- [ ] 🟢 `pedido-whatsapp` com `WhatsAppMessage.orderUrl` disponível (ou stub equivalente).
- [ ] 🟢 Infraestrutura de overlays e toast (`openOverlay`, `closeOverlay`, `showToast`) e HTML `#cart`/FAB.
- [ ] 🟢 `CONFIG.maxQuantity` definido.
- [ ] 🟢 Nenhum banco/schema; nenhuma variável de ambiente.

## Tarefas

- [ ] **T-01**, Implementar `CartLine` com campos/snapshots, `key`, `subtotalCents` e `extrasLabel`.
  - Origem no legado: `index.html:521-543`
  - Critério de pronto: `key` = item+variante+gin+observação; subtotal = `unitCents × quantity`; extras = variante e "com gin".
  - Confiança: 🟢

- [ ] **T-02**, Implementar `Cart.add(selection)` com mesclagem pela chave, limite de 99 e criação de linha nova.
  - Origem no legado: `index.html:546-561`
  - Critério de pronto: mesma chave soma (clamp 99) sem incrementar `nextLineId`; chave nova incrementa e adiciona; retorna a linha.
  - Confiança: 🟢

- [ ] **T-03**, Implementar `findLine`, `changeQuantity` (clamp, remoção em ≤ 0), `remove` e `clear`.
  - Origem no legado: `index.html:562-571`
  - Critério de pronto: quantidade fora da faixa é ajustada; linha removida em 0; clear esvazia `lines` sem resetar `nextLineId`.
  - Confiança: 🟢

- [ ] **T-04**, Implementar `CartView.lineHtml`, `linesHtml` e `fabLabel`.
  - Origem no legado: `index.html:2619-2651`
  - Critério de pronto: linha com thumb/fallback, nome, extras + preço "cada", observação, controles (±/remover) e subtotal; `aria-label` nos botões; `+` desabilitado em 99.
  - Confiança: 🟢

- [ ] **T-05**, Implementar `refreshCartFab()` (ocultar se vazio; rótulo "Ver pedido · N item(ns) · R$ total"; `aria-label`).
  - Origem no legado: `index.html:2799-2805`
  - Critério de pronto: 0 linhas → `hidden`; 1 item → singular; total formatado.
  - Confiança: 🟢

- [ ] **T-06**, Implementar `openCart`, `closeCart` e `renderCart` (alternância de vazio/resumo/barra/limpar; render das linhas; chamada a `refreshCartOrderLink`).
  - Origem no legado: `index.html:2811-2828`
  - Critério de pronto: diálogo abre com foco no Voltar; vazio exibe mensagem; fechamento devolve foco ao FAB se visível.
  - Confiança: 🟢

- [ ] **T-07**, Implementar `handleCartAction` e listeners delegados em `#cartLines` (plus/minus/remove) com re-render, atualização do FAB e restauração de foco.
  - Origem no legado: `index.html:2856-2868,2915-2918`
  - Critério de pronto: ações alteram estado; foco tenta permanecer no mesmo botão; fallback para "−"/Voltar.
  - Confiança: 🟢

- [ ] **T-08**, Implementar "Limpar pedido": `cart.clear()`, limpar `#cartObs`, `renderCart()`, `refreshCartFab()` e foco no Voltar.
  - Origem no legado: `index.html:2907-2913`
  - Critério de pronto: sacolinha vazia, observação vazia, FAB oculto, foco em Voltar.
  - Confiança: 🟢

- [ ] **T-09**, Integrar o evento `input` de `#cartObs` com `refreshCartOrderLink` (sem re-renderizar linhas) e o botão/FAB com os overlays.
  - Origem no legado: `index.html:2914,2905-2906`
  - Critério de pronto: digitar observação atualiza o link/totais sem recriar linhas; clicar no FAB abre a sacolinha.
  - Confiança: 🟢

- [ ] **T-10**, Implementar persistência local da sacolinha (`localStorage`) com expiração curta (ex.: mesmo dia), carregamento no bootstrap, limpeza após o envio e degradação para memória se o storage falhar (Q5).
  - Origem no legado: não implementado (estado em memória)
  - Critério de pronto: recarregar preserva o pedido dentro do prazo; expirado/limpo/enviado fica vazio; sem localStorage o app continua funcionando.
  - Confiança: 🟢 (decisão) / 🟡 (detalhes de implementação)

- [ ] **T-11**, Integrar a limpeza da persistência ao acionamento do botão "Pedir no WhatsApp" e ao "Limpar pedido" (Q5).
  - Origem no legado: não implementado
  - Critério de pronto: após acionar o pedido ou limpar, a chave persistida fica vazia; sem storage, o app funciona em memória.
  - Confiança: 🟢/🟡

## Tarefas de Teste

- [ ] **TT-01**, Teste de adição e mesclagem (mesma seleção × seleção com observação diferente).
- [ ] **TT-02**, Teste de limite de 99 por linha e remoção em quantidade 0.
- [ ] **TT-03**, Teste de remover linha, limpar sacolinha e estado vazio.
- [ ] **TT-04**, Teste de total e contagem (caso de referência R$ 169,00 e 4 itens).
- [ ] **TT-05**, Teste de FAB (oculto/visível, plural/singular, aria-label).
- [ ] **TT-06**, Teste de observação geral (link/total atualizados, linhas não re-renderizadas).
- [ ] **TT-07**, Teste de foco após ações e fechamento (Voltar/FAB).
- [ ] **TT-08**, Teste de acessibilidade básica do diálogo (ARIA, teclado, foco preso).
- [ ] **TT-09**, Teste de recarga (carrinho esvazia) para documentar o comportamento atual.

- [ ] **TT-10**, Testar persistência da sacolinha no reload, expiração, limpeza após envio e limpar (Q5).
- [ ] **TT-11**, Testar degradação com `localStorage` indisponível/cheio.

## Tarefas de Migração de Dados

- 🟢 Não aplicável: sem banco/migração.

## Ordem Sugerida

1. T-01, T-02 e T-03 (modelo da sacolinha).
2. T-04, T-05 e T-06 (views/estado da UI).
3. T-07, T-08 e T-09 (ações, limpar, integração de link/overlay).
4. T-10 e TT-01..TT-09 (decisão e testes).

## Lacunas Pendentes (🔴)

- 🟢 **Q5:** persistir em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após o envio; reaproveitar pedido anterior fica fora de escopo. 🟡 Detalhes de chave/formato/gatilho a implementar.
- 🟡 Chave de mesclagem com separador `|` — risco teórico de colisão.
- 🟡 Sem testes automatizados; sem auditoria de acessibilidade.
- 🟢 `clear()` não reinicia `nextLineId` (comportamento interno atual).
