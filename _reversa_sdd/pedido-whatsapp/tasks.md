# Pedido via WhatsApp, Tarefas de Implementação

> Unit `pedido-whatsapp` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 Unit `sacolinha` implementada (`Cart`, `CartLine`, `renderCart`, `cartObs`).
- [ ] 🟢 Unit `identidade-contato`/`CONFIG` com `whatsappUrl` e `ginExtraCents`.
- [ ] 🟢 `Money.format` e `Text.cleanObservation` disponíveis.
- [ ] 🟢 HTML com `[data-whatsapp-link]`, `#ginPrice`, `#ginCheck`, `#cartTotal`, `#cartOrderTotal`, `#cartOrderBtn`, `#cartObs`.
- [ ] 🟢 Nenhum banco/schema; nenhuma variável de ambiente.

## Tarefas

- [ ] **T-01**, Implementar `WhatsAppMessage.format(cart, generalObservation)` com cabeçalho, linhas, extras, observações, total e observação geral.
  - Origem no legado: `index.html:574-588`
  - Critério de pronto: formato exato do `design.md`; extras só quando houver; `Obs:` só quando não vazio; total via `Money.format`.
  - Confiança: 🟢

- [ ] **T-02**, Implementar `WhatsAppMessage.orderUrl(cart, generalObservation)` com `CONFIG.whatsappUrl + "?text=" + encodeURIComponent(mensagem)`.
  - Origem no legado: `index.html:590-593`
  - Critério de pronto: URL decodificada contém a mensagem gerada; base é a URL configurada.
  - Confiança: 🟢

- [ ] **T-03**, Implementar `refreshCartOrderLink()` para atualizar `#cartTotal`, `#cartOrderTotal` e `href` de `#cartOrderBtn` a partir de `cart` e `#cartObs.value`.
  - Origem no legado: `index.html:2806-2810`
  - Critério de pronto: mudanças no carrinho/observação atualizam totais e `href`.
  - Confiança: 🟢

- [ ] **T-04**, Implementar `applyWhatsappLinks()`: aplicar `CONFIG.whatsappUrl` a todos os `[data-whatsapp-link]` e atualizar `#ginPrice`/`aria-label` do gin.
  - Origem no legado: `index.html:2674-2681`
  - Critério de pronto: hero e rodapé com o número configurado (sem texto); preço/ARIA do gin formatados.
  - Confiança: 🟢

- [ ] **T-05**, Integrar `refreshCartOrderLink` aos pontos de atualização do carrinho (`renderCart`) e ao evento `input` de `#cartObs`.
  - Origem no legado: `index.html:2811-2818,2914`
  - Critério de pronto: qualquer alteração de itens/observação atualiza o link; digitar observação não re-renderiza linhas.
  - Confiança: 🟢

- [ ] **T-06**, Garantir os atributos do botão de pedido (`target="_blank"`, `rel="noopener"`) e a ausência de handler de clique (navegação nativa da âncora).
  - Origem no legado: `index.html:382-385`
  - Critério de pronto: clicar abre o WhatsApp em nova aba; o href é atualizado dinamicamente.
  - Confiança: 🟢

- [ ] **T-07**, Integrar os links fixos do hero/rodapé ao bootstrap (`applyWhatsappLinks`) e manter os dois links sem `text`.
  - Origem no legado: `index.html:264,296,2940`
  - Critério de pronto: ambos abrem a conversa comum; nenhum leva o pedido.
  - Confiança: 🟢

- [ ] **T-08**, Manter apenas observação livre (sem campos estruturados de cliente); registrar a evolução condicional (campo opcional "mesa" se QR por mesa; endereço apenas com delivery) (Q6).
  - Origem no legado: não implementado
  - Critério de pronto: nenhum campo obrigatório novo; observação livre preservada; condicional documentada.
  - Confiança: 🟢

- [ ] **T-09**, Validar o formato da mensagem com o restaurante na entrega e versionar qualquer mudança do contrato (Q12).
  - Origem no legado: `WhatsAppMessage.format`/`orderUrl`; sem validação registrada
  - Critério de pronto: retorno do restaurante registrado; mudanças versionadas em `contracts.md`.
  - Confiança: 🟢

- [ ] **T-10**, Registrar a restrição de escopo (consulta + WhatsApp, sem pagamento/entrega/status/estoque/backend) nas specs e no README do projeto futuro (Q7).
  - Origem no legado: ausência de tais recursos (comportamento confirmado)
  - Critério de pronto: restrição documentada como decisão de arquitetura.
  - Confiança: 🟢

## Tarefas de Teste

- [ ] **TT-01**, Teste do caso de referência R$ 169,00 (Moqueca + jarra de acerola + 2 Sprite) na mensagem.
- [ ] **TT-02**, Teste de linha com variante e gin (extras e preço).
- [ ] **TT-03**, Teste de observação por linha e observação geral; ausência quando vazias.
- [ ] **TT-04**, Teste de linha sem extras/sem observação.
- [ ] **TT-05**, Teste de `encodeURIComponent` (decodificação do `text` igual à mensagem).
- [ ] **TT-06**, Teste de atualização do link ao alterar carrinho e ao digitar observação.
- [ ] **TT-07**, Teste dos links fixos (hero/rodapé) sem `text`.
- [ ] **TT-08**, Teste do preço/ARIA do gin derivados de `CONFIG.ginExtraCents`.

- [ ] **TT-09**, Testar ausência de campos estruturados de cliente e preservação da observação livre (Q6).
- [ ] **TT-10**, Validar o formato/contrato da mensagem com o restaurante (ação de entrega, Q12).

## Tarefas de Migração de Dados

- 🟢 Não aplicável: sem banco/migração.

## Ordem Sugerida

1. T-01 e T-02 (formatação/URL).
2. T-03 e T-05 (atualização do link).
3. T-04 e T-07 (links fixos e gin).
4. T-06, T-08 e TT-01..TT-08 (atributos, decisão e testes).

## Lacunas Pendentes (🔴)

- 🟢 **Q6/Q7/Q12:** apenas observação livre; escopo restrito a cardápio+WhatsApp; formato vigente a validar com o restaurante na entrega.
- 🟡 Deep link sem fallback/tratamento de falha; sem limite total de mensagem no JS.
- 🟡 Sem testes automatizados do formato da mensagem.
- 🟢 Nota fixa de gin "R$ 5,00" na categoria Drinks (BR-46) pode divergir de `CONFIG`.
