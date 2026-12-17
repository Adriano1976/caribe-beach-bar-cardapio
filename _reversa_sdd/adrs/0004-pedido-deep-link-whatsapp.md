# ADR 0004 — Fechar o pedido via deep link do WhatsApp com mensagem formatada no cliente

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commit `4062d0d`)
- **Decidido por:** Adriano Santos
- **Confiança:** 🟢 CONFIRMADO

## Contexto

Sem backend (ADR 0001), o sistema precisava entregar o pedido montado ao restaurante. O canal já usado pela casa é o WhatsApp; o `README.md` descreve explicitamente "enviar uma única mensagem para o WhatsApp do restaurante" e lista o número (79) 99849-7510. O cliente está no celular e já usa o app.

## Decisão

Não implementar checkout/backend. A sacolinha monta uma mensagem de texto determinística (itens, variantes/extras, observações, total) e o botão "Pedir no WhatsApp" abre `https://wa.me/+5579998497510?text=<mensagem codificada>`. Os demais botões de WhatsApp (hero/rodapé) levam ao mesmo número, sem texto. O número/URL fica centralizado em `CONFIG`.

## Evidências

- `CONFIG.whatsappUrl = "https://wa.me/+5579998497510"` (L407).
- `WhatsAppMessage.format(cart, generalObservation)` e `orderUrl` (L574–L594), com `encodeURIComponent` (L592).
- `refreshCartOrderLink()` atualiza o `href` do botão da sacolinha (L2806–L2809); `applyWhatsappLinks()` aplica o número aos links fixos (L2674–L2677).
- `README.md`: "Sacolinha com vários itens ... envia uma única mensagem para o WhatsApp"; teste de referência R$ 169,00.
- Commit `4062d0d` já trazia o fluxo e o título "sacolinha e pedido pelo WhatsApp".

## Consequências

- 🟢 Zero infraestrutura de pedido; o integrador é o próprio app WhatsApp do cliente.
- 🟢 O "contrato" do pedido é o texto formatado; o restaurante recebe tudo em uma mensagem, com total e observações.
- 🟢 Trocar o número exige editar apenas `CONFIG` (nos dois HTMLs; ver ADR 0005).
- 🟡 Não há status, confirmação, histórico, pagamento, entrega, taxa, validação de disponibilidade ou pedido mínimo no sistema.
- 🟡 A mensagem depende do cliente concluir o envio no WhatsApp; o app não sabe se o pedido foi enviado/recebido.
- 🟡 Alterações no formato da mensagem são mudanças de contrato com o atendimento e não têm testes automatizados.
- 🟡 A nota fixa "R$ 5,00" da categoria Drinks não deriva de `CONFIG.ginExtraCents` (L1374).
- 🟢 **Q6:** apenas observação livre; campo opcional "mesa" somente se o pedido for por mesa via QR; endereço apenas com delivery. **Q12:** formato a validar com o restaurante na entrega.
